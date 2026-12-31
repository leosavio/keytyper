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
| Testes | `tests/` (pytest), `.github/workflows/test.yml` | Linux 3.11–3.15, macOS e Windows 3.15; flake8, black 26.10.1, isort 9.0.2 (perfil black), mypy |
| Release | `.github/workflows/publish.yml` (tag `v*`) | versão da tag confere com o `pyproject.toml`; build com `uv build`, `twine check`, instalação em 3 SOs × 2 Pythons, Trusted Publishing (`testpypi` para `-rc.N`, `pypi` para a final), release no GitHub com os mesmos arquivos |
| Segurança | `.github/workflows/security.yml` (zizmor), `.github/dependabot.yml`, settings do repo | CodeQL, Dependabot, secret scanning e push protection pelas settings |

## Estado atual

> Última atualização: 2026-12-31

- **v0.1.1 no PyPI** (2026-12-31): release de ferramentas de desenvolvimento, sem mudança de
  comportamento. `v0.1.1-rc.1` no TestPyPI antes; primeira execução do `publish.yml` com
  `setup-uv` 10.4.2. Trusted Publishing com attestation PEP 740, conta `leosavio`.
- **v0.1.0** (2026-11-27): primeira versão no PyPI. Os tokens de 2025 foram revogados e os
  secrets apagados em 2026-11-28.
- **Lint:** `isort` com `profile = "black"` no `pyproject.toml`, checado no CI (`test.yml`) e no
  `tox -e isort`. O ambiente `tox -e docs` e o Sphinx saíram (não há `docs/`). O `flake8` do CI
  só falha em E9/F63/F7/F82; E501 e E722 aparecem sem falhar o build.
- **Python 3.15 local:** use `uv` recente (`uvx --from uv==0.14.0 uv ...`). O 0.11.8 só oferece
  o `3.15.0a8`, em que `black`, `mypy` e `pytest` quebram ao importar.
- **Fora do Dependabot:** os `rev` do `.pre-commit-config.yaml` (black 23.3.0, isort 5.12.0,
  mypy 1.3.0) e as versões fixadas no `test.yml` (black 26.10.1, isort 9.0.2).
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
