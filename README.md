<div align="center">

![ShyCore — motor neural híbrido](assets/capa.svg)

**Infraestrutura de inferência neural local, construída para evoluir.**

Motor híbrido · CPU e GPU · Arquitetura multilíngue · Studio

[Arquitetura](docs/arquitetura.md) · [Laboratório](docs/pesquisa-neural.md) · [Studio](docs/studio.md) · [Compatibilidade](docs/compatibilidade.md) · [Roadmap](ROADMAP.md) · [Releases](https://github.com/Shiyori-ai/ShyCore/releases)

**Em desenvolvimento — sem versão pública para download**

</div>

## O que é ShyCore?

ShyCore é o motor neural desenvolvido por **[Elias (Myster)](https://github.com/Im-Myster)** para sustentar a inteligência artificial pessoal [Shiyori](https://github.com/Shiyori-ai). A proposta é evoluir para uma infraestrutura independente de inferência, capaz de executar modelos compatíveis do próprio usuário sem depender da personalidade, memória ou ferramentas privadas da Shiyori.

ShyCore é o motor; Shiy é a família de modelos e perfis neurais. A origem dos pesos deve ser identificada separadamente.

## Engenharia híbrida

![Arquitetura multilíngue](assets/motor-hibrido.svg)

| Tecnologia | Responsabilidade na engenharia |
|---|---|
| C | ABI e interoperabilidade nativa. |
| C++ | Tensores, projeções, operações matemáticas e núcleo CPU. |
| Rust | Carregamento GGUF, amostragem e contratos de memória. |
| CUDA C++ | Operações GPU, buffers residentes e fusão de kernels. |
| Python | Referência matemática, experimentos, avaliação e treinamento. |

O ShyCore combina implementações neurais próprias em uma arquitetura híbrida. A comunicação entre linguagens, o carregamento de modelos, a amostragem e operações CPU/GPU já possuem validações experimentais em hardware real. A integração completa do núcleo independente continua em desenvolvimento.

![Fluxo de inferência](assets/fluxo-neural.svg)

[Entenda a arquitetura, tokenização, atenção, recorrência, quantização e MoE →](docs/arquitetura.md)

## ShyCore Studio

![Mockup do Studio](assets/studio.svg)

Interface gráfica independente para executar modelos locais. O protótipo web privado já inclui chat com transmissão incremental, perfis de personalidade, catálogo externo experimental, downloads com verificação de integridade, telemetria disponível e histórico de medições. Foi implementada uma ligação experimental ao núcleo próprio CPU de referência. A distribuição pública continua condicionada à homologação da inferência, compatibilidade e empacotamento.

O objetivo é permitir que qualquer usuário de um modelo suportado utilize o motor sem ter acesso à Shiyori pessoal. O mockup é conceitual, não uma captura de execução.

| Produto | Finalidade | Estado |
|---|---|---|
| ShyCore Runtime | Motor de inferência | Em desenvolvimento |
| ShyCore Studio | Interface gráfica | Protótipo privado |
| ShyCore CLI | Terminal | Planejado |
| ShyCore Server | API local para outras aplicações | Planejado |
| ShyCore SDK | Integração por desenvolvedores | Planejado |

[Conheça o Studio →](docs/studio.md)

## Pesquisa e desempenho

![Experimento de prefill](assets/pesquisa.svg)

Em um ensaio de 128 tokens, a variante experimental com staging persistente reduziu a mediana de prefill de 44,55 s para 29,50 s frente ao processamento escalar. A igualdade interna dos logits foi registrada nesse cenário. Não é benchmark geral de geração nem garantia de equivalência ao motor de transição.

[Metodologia, resultados e limitações →](docs/pesquisa-neural.md)

## Compatibilidade

O ShyCore está sendo desenvolvido com uma arquitetura neural modular, projetada para suportar diferentes famílias de modelos, arquiteturas densas e MoE, múltiplos formatos de pesos e estratégias de quantização. A compatibilidade será ampliada progressivamente mediante validações de precisão, desempenho e estabilidade.

[Matriz de compatibilidade →](docs/compatibilidade.md)

## Downloads e código-fonte

**Não há versão instalável publicada nesta etapa.** Quando houver uma release validada, ela será publicada na [área oficial de Releases](https://github.com/Shiyori-ai/ShyCore/releases).

Este é o repositório público oficial de documentação e futura distribuição de binários. Não contém o código-fonte do motor, pesos privados, ferramentas da Shiyori, credenciais ou dados pessoais. As obrigações de licenças e atribuições das dependências serão observadas antes de distribuir os binários.

[Política de distribuição →](docs/distribuicao.md) · [Histórico](CHANGELOG.md) · [Roteiro](ROADMAP.md)

<div align="center">

**ShyCore** · Tecnologia da [Shiyori](https://github.com/Shiyori-ai) · Criado por [Elias / Myster](https://github.com/Im-Myster)

</div>
