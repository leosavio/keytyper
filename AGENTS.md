# AGENTS.md — keytyper

> Contrato de contexto para agentes (LLM) e para o operador. Atualize "Estado atual" ao encerrar
> uma sessão relevante. Data plane do portfólio: `~/Tarscase/workspacePessoal/leosavio-org`.

## O que é

Lib Python MIT, repo `leosavio/keytyper`: saída de terminal com efeito de digitação, cores e
formatação, sem dependências (só a biblioteca padrão). Publicada no PyPI como `keytyper`.

## Stack

| Componente | Tecnologia | Nota |
|---|---|---|
| Código | `keytyper/keytyper.py`, `keytyper/__init__.py` (`__version__`) | Python 3.11–3.15, tipado (`py.typed`) |
| Empacotamento | `pyproject.toml` (setuptools ≥ 77, licença SPDX `MIT`) | sem `setup.py` |
| Testes | `tests/` (pytest), `.github/workflows/test.yml` | Linux 3.11–3.15, macOS e Windows 3.15; flake8, black 26.10.1, mypy |
| Release | `.github/workflows/publish.yml` (tag `v*`) | versão da tag confere com o `pyproject.toml`; build com `uv build`, `twine check`, instalação em 3 SOs × 2 Pythons, Trusted Publishing (`testpypi` para `-rc.N`, `pypi` para a final), release no GitHub com os mesmos arquivos |
| Segurança | `.github/workflows/security.yml` (zizmor), `.github/dependabot.yml`, settings do repo | CodeQL, Dependabot, secret scanning e push protection pelas settings |

## Estado atual

> Última atualização: 2026-12-31

- **v0.1.0 no PyPI** (2026-11-27), por Trusted Publishing e com attestation PEP 740, pela conta
  `leosavio`. Os tokens de 2025 foram revogados e os secrets apagados em 2026-11-28.
- **2026-12-31:** mergeados os PRs do Dependabot #3 (`setup-uv` 10.4.2, `9ca41b6`) e #2 (pisos do
  `requirements-dev.txt`, `d08c202`). Sem release: nada muda para quem instala. `main` verde
  (Linux 3.11–3.15, macOS, Windows, zizmor, CodeQL); nenhum alerta aberto de CodeQL ou Dependabot.
- **Python 3.15 local:** use `uv` recente. O 0.11.8 só oferece o `3.15.0a8`, em que `black`,
  `mypy` e `pytest` quebram ao importar.
- **Fora do CI:** `isort` (usado em `tox -e format` e no pre-commit) acusa 4 arquivos, já antes do
  bump; `flake8` reporta E501 e E722 sem falhar o build.
- Acompanhamento: leosavio/leosavio-org#91. Decisão P2 (org própria) é do operador.

## Comandos

```sh
uv run --no-project --python 3.12 --with pytest --with pytest-mock --with . pytest -q tests
uvx black --check keytyper tests examples
uvx mypy keytyper
uv build && uvx twine check --strict dist/*
git tag -a v0.1.1-rc.1 -m "keytyper v0.1.1-rc.1" && git push origin v0.1.1-rc.1   # TestPyPI
```

## Guardrails

- Versão: o `pyproject.toml` e o `__version__` guardam a versão base (`X.Y.Z`); a tag de
  pré-release só acrescenta o sufixo no build. Versão publicada no PyPI não pode ser substituída:
  teste antes com uma tag `-rc.N` (TestPyPI).
- Nenhum token do PyPI em secret: a publicação é só por Trusted Publishing.
