# Distribuição e isolamento

[← Início](../README.md)

O objetivo é distribuir somente os componentes compilados necessários à inferência, acompanhados de documentação, avisos legais e dependências autorizadas.

| Componente | Distribuição pretendida |
|---|---|
| ShyCore Runtime | Binários e bibliotecas do motor. |
| ShyCore Studio | Aplicativo gráfico empacotado. |
| CLI / Server / SDK | Interfaces públicas e contratos, quando implementados e validados. |
| Código-fonte privado | Não será publicado neste repositório. |
| ShyMemory, ShySelf, ShySocial e ferramentas privadas | Não serão incluídos. |
| Pesos, configurações, credenciais e sessões pessoais | Não serão incluídos. |

## Critérios de liberação

1. Validar a integração do Studio com o núcleo próprio do ShyCore, a inferência real e os casos de erro nas plataformas anunciadas. Não apresentar um backend de transição como distribuição do motor independente.
2. Auditar dependências, licenças e atribuições; cumprir as obrigações de redistribuição aplicáveis.
3. Inspecionar a composição do pacote e excluir módulos privados, dados e segredos.
4. Testar instalação limpa, abertura de modelo local e encerramento seguro.
5. Publicar versão, notas, matriz de compatibilidade e hashes de integridade.
6. Manter distinção entre versão experimental e estável.

## Downloads

**Ainda não há binários públicos ou instalador disponível.** As futuras versões serão disponibilizadas na [área de Releases](https://github.com/Shiyori-ai/ShyCore/releases).

O fato de o projeto manter seus fontes privados não implica proteção absoluta contra engenharia reversa. A documentação pública não concede acesso a ferramentas ou dados da Shiyori. Nenhuma licença de uso de binários próprios é presumida: os termos serão definidos antes da distribuição.
