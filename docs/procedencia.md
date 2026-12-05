# Procedência técnica e escopo

[← Início](../README.md)

O produto ShyCore é o projeto de motor neural próprio. Seu núcleo independente, em desenvolvimento, não deve ser confundido com os protótipos e o backend operacional de transição da Shiyori. A primeira implementação interna do Studio utilizou a ABI desse backend, que contém llama.cpp e GGML. O protótipo agora possui uma ligação experimental separada ao núcleo próprio CPU de referência. O adaptador antigo permanece restrito ao desenvolvimento interno e não integra o pacote independente pretendido. A inferência do Studio ainda não foi homologada.

A integração do Studio com o núcleo próprio e a validação de inferência completa são requisitos para anunciar a versão independente. Não há binários públicos nesta etapa. A procedência de modelos, pesos, referências matemáticas e dependências será preservada, e os avisos de licença correspondentes acompanharão qualquer distribuição efetiva.
