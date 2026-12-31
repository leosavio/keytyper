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
| Testes | `tests/` (pytest), `.github/workflows/test.yml` | Linux 3.11–3.15, macOS e Windows 3.15; flake8, black, isort (perfil black) fixados em `requirements-lint.txt`, mypy |
| Release | `.github/workflows/publish.yml` (tag `v*`) | versão da tag confere com o `pyproject.toml`; build com `uv build`, `twine check`, instalação em 3 SOs × 2 Pythons, Trusted Publishing (`testpypi` para `-rc.N`, `pypi` para a final), release no GitHub com os mesmos arquivos |
| Segurança | `.github/workflows/security.yml` (zizmor), `.github/dependabot.yml`, settings do repo | CodeQL, Dependabot, secret scanning e push protection pelas settings |

## Estado atual

> Última atualização: 2026-12-31

- **v0.1.1 no PyPI** (2026-12-31): release de ferramentas de desenvolvimento, sem mudança de
  comportamento. `v0.1.1-rc.1` no TestPyPI antes; primeira execução do `publish.yml` com
  `setup-uv` 10.4.2. Trusted Publishing com attestation PEP 740, conta `leosavio`.
- **v0.1.0** (2026-11-27): primeira versão no PyPI. Os tokens de 2025 foram revogados e os
  secrets apagados em 2026-11-28.
- **Lint:** black, isort e flake8 fixados em `requirements-lint.txt` (o Dependabot de pip
  acompanha), instalado pelo `test.yml` e pelos ambientes `flake8`, `black`, `isort` e `format`
  do tox; isort com `profile = "black"`. O flake8 do CI e do `tox -e flake8` só falha em
  E9/F63/F7/F82; ficam conhecidos, sem falhar o build, 1 E501 e 1 E722 em `keytyper/`.
  O `tox -e docs`, o Sphinx e o pre-commit saíram: CI e tox são a fonte dos checks.
- **Python 3.15 local:** use `uv` recente (`uvx --from uv==0.14.0 uv ...`). O 0.11.8 só oferece
  o `3.15.0a8`, em que `black`, `mypy` e `pytest` quebram ao importar.
- Acompanhamento: leosavio/leosavio-org#91. P2: conta pessoal por enquanto (operador, 2026-12-31).

## Comandos

```sh
uv run --no-project --python 3.12 --with pytest --with pytest-mock --with . pytest -q tests
uvx black --check keytyper tests examples
uvx isort --check-only --diff keytyper tests examples
uvx mypy keytyper
uv build && uvx twine check --strict dist/*
git tag -a v0.1.2-rc.1 -m "keytyper v0.1.2-rc.1" && git push origin v0.1.2-rc.1   # TestPyPI
```

## Guardrails

- Versão: o `pyproject.toml` e o `__version__` guardam a versão base (`X.Y.Z`); a tag de
  pré-release só acrescenta o sufixo no build. Versão publicada no PyPI não pode ser substituída:
  teste antes com uma tag `-rc.N` (TestPyPI).
- Nenhum token do PyPI em secret: a publicação é só por Trusted Publishing.
