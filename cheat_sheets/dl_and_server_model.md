# Télécharger et servir un modèle GGUF

## À quoi ça sert

- Télécharger un modèle quantifié (GGUF) ou autre depuis HuggingFace Hub via la CLI `hf`.
- Le servir localement avec `llama-server` (API compatible OpenAI).
- Accéder au modèle via une interface web avec OpenWebUI.

## Installation

### Environnement HuggingFace CLI

```bash
uv init --bare models_hub
cd models_hub
uv venv && source .venv/bin/activate
uv add huggingface_hub
hf -h  # vérification
```

## Télécharger un modèle depuis HuggingFace

Chercher un modèle sur <https://huggingface.co/models>

Par défaut, les modèles sont stockés dans `~/.cache/huggingface/hub`.
Utiliser `--local-dir` pour choisir l'emplacement.

```bash
# Fichier précis
mkdir gemma4
hf download yuxinlu1/gemma-4-12B-agentic-fable5-composer2.5-v2-3.5x-tau2-GGUF \
    gemma4-v2-Q4_K_M.gguf --local-dir ./gemma4

# Par pattern (évite de tout télécharger)
hf download yuxinlu1/gemma-4-12B-agentic-fable5-composer2.5-v2-3.5x-tau2-GGUF \
    --local-dir ./gemma4 --include "*Q4_K_M.gguf"
```

## Servir avec llama-server

> `llama-server` doit être compilé ou installé au préalable — voir [llama_server_build_cuda.md](llama_server_build_cuda.md).

```bash
llama-server \
    -m ./gemma4/gemma4-v2-Q4_K_M.gguf \
    -ngl 35 \
    --ctx-size 16384 \
    -np 1 \
    --threads 12 \
    --threads-batch 14 \
    --flash-attn on \
    --cache-type-k q8_0 \
    --cache-type-v q8_0 \
    --temp 1.0 \
    --top-p 0.95 \
    --top-k 64 \
    --port 8080
```

Paramètres clés :

| Flag | Signification |
| --- | --- |
| `-ngl` | Couches à offloader sur le GPU (`99` = tout sur GPU) |
| `--ctx-size` | Taille du contexte en tokens |
| `-np` | Nombre de slots parallèles (connexions simultanées) |
| `--flash-attn on` | Active Flash Attention (réduit la VRAM) |
| `--cache-type-k/v` | Quantification du KV cache (`q8_0` = bon compromis) |

Vérifier que le serveur répond :

```bash
curl http://localhost:8080/health
# Endpoint compatible OpenAI :
# http://localhost:8080/v1/chat/completions
```

## Connecter OpenWebUI

### Installer OpenWebUI

> Supporte Python 3.11 et 3.12 (juin 2026).

```bash
cd ~
uv init --bare openwebui --python 3.12
cd openwebui
uv venv --python 3.12 && source .venv/bin/activate
uv add open-webui
```

Dans un nouveau terminal, lancer OpenWebUI :

```bash
open-webui serve --port 8090
```

Dans le navigateur → `http://localhost:8090` :

1. Créer un compte admin.
2. Aller dans **Paramètres → Connexions → OpenAI**.
3. Remplacer l'URL par `http://localhost:8080`.

![Connexion au serveur](assets/001_oi_connection.png)

![URL OpenAI](assets/002_oi_openai_url.png)

![Configuration URL OpenAI](assets/003_oi_openai_url_config.png)


> Via Docker : <https://docs.openwebui.com/getting-started/quick-start/>

## Pièges fréquents

- **`HF_HOME` non définie** : les modèles s'accumulent dans `~/.cache`. Définir `export HF_HOME=/chemin/voulu` ou toujours utiliser `--local-dir`.
- **`-ngl` trop élevé** : si le modèle dépasse la VRAM disponible, le serveur crashe. Commencer bas et augmenter progressivement.
- **Conflit de ports** : `llama-server` et OpenWebUI ne peuvent pas partager le même port. Utiliser ex. `8080` et `8090`.
- **Python incompatible** : OpenWebUI nécessite 3.11 ou 3.12 — forcer avec `uv venv --python 3.12`.

## À retenir

- `hf download <repo> <fichier> --local-dir <dir>` pour cibler un fichier précis.
- `--include "*Q4_K_M.gguf"` filtre par pattern et évite de tout télécharger.
- `llama-server` expose `/v1/chat/completions` → compatible avec tout client OpenAI.
- OpenWebUI se connecte à `llama-server` via l'URL de l'API dans les paramètres.
- Pour compiler `llama-server` depuis les sources → [llama_server_build_cuda.md](llama_server_build_cuda.md).
