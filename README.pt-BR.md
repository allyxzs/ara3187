# 🔑 ARA 3187 · Inventário de Contas e Autenticação em Dois Fatores

![ARA 3187](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Liste suas contas e onde o dois fatores está ligado — sem senhas. (Backup e segurança · ARA 31xx)

## O que faz
Uma ferramenta interativa de verdade (Inventário de contas e autenticação em dois fatores), dicas de campo e notas. Interface completa em inglês, português e espanhol, com preferência de idioma salva. Tudo que você digita fica só no seu navegador (localStorage); nada é enviado a lugar algum.

## Como usar
Abra `index.html` em qualquer navegador. Sem build, sem conta, sem servidor. Repositório: https://github.com/allyxzs/ara3187

## Testes
`node tests/run.mjs`

## Limites honestos
Uma utilidade local-first pequena para uso pessoal, não uma referência profissional completa. Os dados vivem só neste navegador e somem se os dados do site forem apagados — exporte o que for importante. CI e GitHub Pages não são afirmados como ativos neste README; se `.github/workflows/` estiver presente, confira o estado na aba Actions.

NUNCA digite senhas reais, códigos ou chaves de recuperação aqui. Isto é só um inventário de nomes de contas e estado do 2FA, guardado neste navegador.

MIT · ARA 31xx · Hub da família: https://github.com/allyxzs/ara3199
