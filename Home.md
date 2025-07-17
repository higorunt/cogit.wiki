# COGIT - Cognition Git

Bem-vindo à Wiki do **COGIT**, um sistema de controle de versão que combina Git com Inteligência Artificial.

## O que é o COGIT?

O COGIT é basicamente um Git que entende o que você está fazendo no código. Desenvolvido em Rust, ele não só versiona arquivos mas também analisa semanticamente as mudanças usando embeddings da OpenAI.

## Páginas da Wiki

### Começando
- **[Visão Geral](Visao-Geral)** - Entenda o projeto
- **[Instalação](Instalacao)** - Como instalar
- **[Guia Rápido](Guia-Rapido)** - Primeiros passos

### Referência
- **[Comandos CLI](Comandos-CLI)** - Lista dos comandos
- **[Arquitetura](Arquitetura-Sistema)** - Como funciona por dentro
- **[Sistema de IA](Sistema-IA)** - Integração com embeddings

### Contexto do Projeto
- **[Projeto Acadêmico](Projeto-Academico)** - Contexto da UnB
- **[Aspectos de Rust](Aspectos-Rust)** - Por que Rust foi usado

## Exemplo Rápido

```bash
# Inicializar repositório
cogit init

# Adicionar arquivos 
cogit add .

# Fazer commit (com análise IA automática)
cogit commit -m "Implementar autenticação"

# Perguntar para a IA sobre o código
cogit ask -q "Como funciona a autenticação?"
```

## Principal Diferença do Git

A grande sacada do COGIT é que ele processa apenas as **mudanças** (diffs) ao invés de arquivos inteiros. Isso economiza 90% dos tokens da OpenAI e torna os commits muito mais rápidos.

## Equipe

- **Higor Roger de Freitas Santos** - 221006440
- **Evelyn Caroline Morais Targino** - 221006404

**Professor:** Marcelo Ladeira  
**Disciplina:** Linguagens de Programação  
**UnB - 2025.1** 