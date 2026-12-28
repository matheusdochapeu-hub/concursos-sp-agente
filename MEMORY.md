# MEMORY — Concursos SP Agente

## [2026-12-28 12:55] - Revisão e Correção Automática (/autofix)

### 🔍 Problemas Identificados & Causa Raiz
- **Endpoints públicos**: o POST de acessos usava token público sem rate limit; a chave de admin de estatísticas viajava na URL (`?admin=`), ficando em histórico/referrer/logs.
- **Dependências**: `requirements.txt` usava apenas `>=`, sem versões reproduzíveis.
- **Erros internos**: `doPost`/`doGet` devolviam `String(err)` ao cliente.
- **Status/health** também dependiam de GET com chave de admin na URL.

### 🛠️ Correções Implementadas
- Estatísticas e health passam a exigir POST JSON com `admin` no corpo; GET não aceita mais chave de admin.
- Endpoint público de escrita ganhou rate limit global (300 escritas/minuto via CacheService).
- Painel (`render_site.py`/`docs/index.html`) migrado para POST com `method: 'POST'` e `action: 'stats', admin: chave`.
- Logs de `mostrarChaves` não imprimem mais URL de painel com admin.
- Erros internos são logados e o cliente recebe mensagem genérica.
- Dependências fixadas: requests 2.34.2, beautifulsoup4 4.15.0, google-genai 3.12.0, pydantic 2.14.4, segno 1.6.6, Pillow 13.0.0.

### 🧪 Validação
- `python -m unittest discover -s tests -v`: **48 testes, 0 falhas** (venv com as versões fixadas).
- `python -m compileall`: OK.
- `tools/render_from_json.py --check`: OK.
- `tools/check_inline_js.py docs/index.html`: OK (com `PYTHONIOENCODING=utf-8` no Windows).

### 🧠 Regras & Decisões Aprendidas
- Nunca colocar chave de admin em query string; usar POST body e não logar o segredo.
- O token público de escrita é uma capability pública por design; mitigar com rate limit e rotação periódica, nunca reutilizá-lo como segredo de leitura.
- Fixar versões em `requirements.txt` e validar a suíte após atualizar.
- Pendências: rotacionar o token público atual (as chaves já estão em `docs/contador.json`/HTML) e publicar o Code.gs/planilha; isso exige Apps Script manual.
