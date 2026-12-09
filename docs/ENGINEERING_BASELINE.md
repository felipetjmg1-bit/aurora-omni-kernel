# Baseline de engenharia: Aurora Omni Kernel

> Documento de manutenção baseado nos artefatos e no escopo descritos no repositório. Não equivale a certificação, auditoria de segurança ou validação independente.

## Identificação e maturidade
- **Projeto:** Aurora Omni Kernel
- **Maturidade observada:** API demonstrativa e componentes placeholder
- **Responsável:** Impulso Digital Soluções em IA
- **Repositório:** https://github.com/felipetjmg1-bit/aurora-omni-kernel

## Escopo verificável
Ponte FastAPI com validação simulada de formato de Aurora ID, mais esqueletos Rust e vault não implementados. Não há kernel de sistema operacional, integração TON real ou criptografia funcional comprovada.

## Arquitetura observável
Python; FastAPI; Uvicorn; crate Rust inicial.

## Instalação e execução
Use os pré-requisitos e comandos do [README](../README.md). Se algum passo não estiver documentado, registre-o como pendência em vez de presumir uma instalação funcional.

## Plano mínimo de validação
Testar endpoints e entradas malformadas; verificar dependências; marcar respostas fixas/simuladas; executar cargo test somente após completar o crate.

## Segurança, privacidade e limites
Não apresentar validação de formato como consulta à blockchain; não usar funções cryptográficas placeholder para proteger dados reais.

## Critérios de versão
- [ ] Instalação limpa reproduzível.
- [ ] Testes automatizados executados, com resultado registrado.
- [ ] Configuração e segredos documentados com segurança.
- [ ] Dados de demonstração e dependências externas identificados.
- [ ] Changelog, versão e rollback preparados.
- [ ] Evidências de execução sem credenciais ou dados pessoais.

## Manutenção
Atualize este documento quando houver mudanças verificadas. Separe sempre o que está **planejado**, **implementado**, **testado** e **validado externamente**.
