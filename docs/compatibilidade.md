# Compatibilidade de modelos

[← Início](../README.md)

GGUF é um formato de armazenamento, não uma garantia de execução de qualquer rede neural. Cada arquitetura, tokenizador, quantização e template exige suporte explícito e validação.

## Estado inicial — 05/12/2026

| Família / perfil | Situação |
|---|---|
| Qwen MoE (qwen35moe) | Perfil usado nos experimentos de inferência e no protótipo privado do Studio; validação do Studio pendente. |
| Shiy | Família de perfis da Shiyori; disponibilidade pública e compatibilidade dependem do perfil específico. |
| Llama | Objetivo futuro, sem homologação pública anunciada. |
| Mistral / Mixtral | Objetivo futuro. |
| DeepSeek | Objetivo futuro. |
| Gemma | Objetivo futuro. |
| Phi | Objetivo futuro. |

Uma versão só poderá declarar suporte quando passar por testes de carregamento, tokenização, prefill, decode, critérios de parada, contexto, precisão e estabilidade nos backends anunciados.

O caminho de transição utiliza llama.cpp/GGML; o caminho independente permanece em pesquisa. A existência de suporte em uma dependência não implica suporte na interface Studio nem no novo núcleo independente.

## Hardware

CPU portátil, AVX2 e CUDA são caminhos de pesquisa e validação. Requisitos mínimos de sistema, memória, GPU e drivers serão publicados junto a cada release homologada. Não há requisitos oficiais de instalação definidos nesta etapa.

O usuário deverá obter os próprios modelos de fontes confiáveis e respeitar suas licenças. Pesos privados não serão distribuídos.
