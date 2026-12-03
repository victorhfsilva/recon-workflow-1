# workflow3.1 — Pipeline diário de recon e caça (info disclosure)

Orquestração em lote de recon e testes não destrutivos sobre uma lista de domínios
autorizados. O pipeline roda scanners de superfície/infraestrutura em paralelo e, ao
final, dispara um agente de IA focado em **Information Disclosure** sobre cada
subdomínio ativo descoberto.

- Orquestrador: [`rayder`](https://github.com/devanshbatham/rayder) (`v0.0.4`)
- Formato: YAML com `vars`, `parallel` e `modules[].cmds`
- Saída: `/output/workflow/$(date +%Y-%m-%d)/<dominio>/`

> Uso apenas em escopo autorizado. `scope.txt` é a fonte de verdade do alvo.

---

## Estrutura do repositório

| Caminho | Papel |
|---|---|
| `workflow.yaml` | Orquestração dos módulos (este é o pipeline). |
| `scope.txt` | Lista de domínios autorizados, um por linha. **Ignorado pelo git** (`.gitignore`). |
| `README.md` | Este documento. |

```yaml
vars:
  TOOLS_FOLDER: /opt
  OUTPUT_FOLDER: /output/workflow
  SCOPE_FILE: ./scope.txt

parallel: true
modules:
  - name: info_ia
  - name: iacrawl
  - name: s3scan
  - name: blh
  - name: dnsdangling
  - name: crawlcognito
```

---

## Como executar

Pré-requisitos:

- `rayder` no `PATH` (`/usr/local/bin/rayder`)
- Ferramentas de recon no `PATH`: `subfinder`, `httpx`, `anew`, `iacrawl`,
  `s3scan`, `blh-hunter`, `crawlcognito`
- Python 3.10+ para `dnsdangling` e `pentest-agent`
- Credencial de provedor de IA acessível ao `pentest-agent` (aqui via
  `--opencode-config /home/vps/.config/opencode/opencode.json`, provedor `verboo`)

```bash
cd /home/vps/Tools/engagements/daily/workflow3.1
rayder -w workflow.yaml
```

Cada execução grava em `/output/workflow/<AAAA-MM-DD>/`:

```
/output/workflow/2026-12-03/
├── subfinder/
│   ├── subdomains.txt               # subfinder -dL scope.txt
│   ├── active_subdomains.txt        # httpx (URLs vivas)
│   └── active_subdomains_clean.txt  # sem esquema http(s)://
├── <dominio>/
│   ├── iacrawl.json / iacrawl.md
│   ├── s3scan.md
│   ├── blh-hunter.json
│   ├── dnsdangling.json
│   ├── crawlcognito.json
│   └── (saída do pentest-agent: report.md, findings.json, transcript.jsonl, ...)
└── ...
```

---

## Módulos

Os módulos rodam em paralelo (`parallel: true`). Cada comando usa `xargs` sobre
`scope.txt` e um fallback `|| [ -f ... ]` para que a ausência de saída de uma
ferramenta não derrube o pipeline.

### 1. `info_ia` — enumeração + agente de disclosure

Enumera subdomínios, filtra hosts vivos e roda o `pentest-agent` focado em
`info` sobre cada host ativo.

```bash
subfinder -dL scope.txt -silent -o .../subfinder/subdomains.txt
cat scope.txt | anew .../subfinder/subdomains.txt
cat .../subdomains.txt | httpx -silent -o .../subfinder/active_subdomains.txt
sed 's|https\?://||g' .../active_subdomains.txt > .../active_subdomains_clean.txt

xargs -I{} sh -c '/opt/pentest-agent-2/bin/pentest-agent {} \
  --skills-dir /opt/pentest-agent-core-skills-1/ \
  --class-dir /opt/pentest-agent-disclosure-skills-1/ \
  --focus info --provider verboo \
  --workspace-dir /output/workflow/<data>/{}/ \
  --opencode-config /home/vps/.config/opencode/opencode.json --yes'
```

- `subfinder` — enumeração passiva de subdomínios.
- `anew` — adiciona os domínios do escopo sem duplicar.
- `httpx` — sonda hosts vivos e normaliza para URL.
- `pentest-agent` — agente de IA (ver seção de ferramentas) com foco em
  **information disclosure**, usando as skills de núcleo + as skills de classe
  de disclosure.

### 2. `iacrawl` — credenciais em JS/bundles

```bash
iacrawl scan -d <dominio> -o <dominio>/iacrawl.json --report <dominio>/iacrawl.md --exploit
```

Scanner de credenciais em JavaScript/bundles (52+ serviços, 132 padrões), com
verificação por LLM (Ollama) e motor de exploit seguro.

### 3. `s3scan` — buckets de cloud storage

```bash
s3scan -d <dominio> -o <dominio>/s3scan.md -exploit
```

Scanner multi-cloud (AWS S3, GCS, Azure Blob, DO Spaces) com detecção de
LIST/UPLOAD/DELETE públicos, subdomain takeover e `--exploit` para provar
impacto.

### 4. `blh` — Broken Link Hijacking

```bash
blh-hunter -d <dominio> -o <dominio>/blh-hunter.json --csv
```

Crawler que detecta links externos quebrados e valida se podem ser sequestrados
em 23+ plataformas (redes sociais, serviços).

### 5. `dnsdangling` — subdomain takeover por DNS dangling

```bash
python3 /opt/dnsdangling/dnsdangle_exploit.py <dominio> -o <dominio>/dnsdangling.json
```

Enumera subdomínios, detecta CNAMEs dangling e tenta takeover em serviços cloud
(AWS S3, Azure, GitHub Pages, etc.). Requer `dnspython`; credenciais AWS são
opcionais (só para o passo de takeover).

### 6. `crawlcognito` — AWS Cognito

```bash
crawlcognito -d <dominio> -o <dominio>/crawlcognito.json --enum-subs
```

Descobre configurações de AWS Cognito em HTML/JS e encadeia o fluxo completo de
exploração (registro, confirmação, tokens, JWT, Identity Pool, enumeração IAM).

---

## Ferramentas (em `/opt`)

### Orquestração

| Ferramenta | Caminho | Papel |
|---|---|---|
| `rayder` | `/usr/local/bin/rayder` | Executor de workflows YAML (`vars`/`modules`/`cmds`), com `parallel`, interpolação `{{VAR}}` e `$(...)`. |

### Recon base

| Ferramenta | Papel |
|---|---|
| `subfinder` | Enumeração passiva de subdomínios (`-dL` para lista de domínios). |
| `httpx` | Sondagem de hosts vivos, normalização de URLs. |
| `anew` | Append de linhas únicas (dedup). |

### `pentest-agent-2`

Agente de IA multi-provedor para testes de intrusão autorizados: planeja, executa
ferramentas reais (HTTP, shell, nmap, nuclei, ffuf…), consulta skills/writeups e
entrega `report.md` + `findings.json` + `transcript.jsonl`.

Flags usadas aqui:

| Flag | Efeito |
|---|---|
| `--skills-dir` | Skills de núcleo (metodologia/checklists). |
| `--class-dir` | Skills específicas da classe de vulnerabilidade. |
| `--focus info` | Restringe a execução a Information Disclosure. |
| `--provider verboo` | Provedor de IA (reaproveita credenciais do opencode). |
| `--workspace-dir` | Pasta persistente (entrada + saída cumulativa do engajamento). |
| `--opencode-config` | Reaproveita as chaves do `opencode.json`. |
| `--yes` | Confirma a autorização em modo não interativo. |

### Skills

| Pacote | Caminho | Conteúdo |
|---|---|---|
| Core skills | `/opt/pentest-agent-core-skills-1/` | 83 skills + 15 referências (bug bounty / red team). |
| Disclosure skills | `/opt/pentest-agent-disclosure-skills-1/` | 10 skills de Information Disclosure (metodologia/fuzzing, JS/sourcemaps, API/JSON, GraphQL, cloud/storage, CI/CD, debug, misconfig, cache, OSINT/PII). |

As skills de disclosure têm `tags` que casam com `--focus info` (ex.:
`tags: [info, disclosure, ...]`), garantindo coerência entre foco e material.

### Scanners

| Ferramenta | Linguagem | Foco |
|---|---|---|
| `iacrawl` | Rust | Credenciais em JS/bundles (52+ serviços, 132 padrões), verificação LLM, exploit. |
| `s3scan` | Go | Buckets multi-cloud, LIST/UPLOAD/DELETE, takeover, Lambda fan-out. |
| `blh-hunter` | Rust | Broken Link Hijacking em 23+ plataformas. |
| `dnsdangling` | Python | Subdomain takeover via CNAME dangling. |
| `crawlcognito` | Go | AWS Cognito: descoberta e exploração completa. |

---

## Notas operacionais

- **Escopo**: o agente `pentest-agent` bloqueia hosts fora do alvo e recusa
  endpoints de metadados de nuvem; o `scope.txt` limita todo o pipeline.
- **Paralelismo**: `parallel: true` roda os módulos simultaneamente; cada módulo
  ainda paraleliza por domínio via `xargs`.
- **Idempotência**: `anew` e `--workspace-dir` acumulam resultados sem apagar
  achados de execuções anteriores.
- **Segredos**: chaves de IA ficam no `opencode.json`/ambiente, nunca no
  `workflow.yaml`. O `scope.txt` está no `.gitignore`.
- **Custo**: `info_ia` é o módulo mais caro (LLM por host ativo). Para economizar,
  rode `pentest-agent` com `--dry-run` antes ou limite `active_subdomains_clean.txt`.
