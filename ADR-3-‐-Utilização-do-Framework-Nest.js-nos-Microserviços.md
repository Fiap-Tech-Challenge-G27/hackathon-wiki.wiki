### ADR 3 - Utilização do Framework Nest.js nos Microserviços

- **Data**: 23 de julho de 2024
- **Status**: Proposto
- **Decisores**: Equipe de Arquitetura da Health&Med

#### Contexto
Com a decisão de utilizar uma arquitetura de microserviços, é necessário escolher um framework que facilite o desenvolvimento, a manutenção e a escalabilidade dos microserviços.

#### Problema
Qual framework deve ser utilizado para desenvolver os microserviços, garantindo produtividade e uma estrutura robusta e escalável?

#### Decisão
Optamos por utilizar o framework Nest.js para desenvolver os microserviços.

#### Justificativa
- **Modularidade**: Nest.js oferece uma arquitetura modular, facilitando a organização do código e a manutenção.
- **Escalabilidade**: Suporte robusto para criação de aplicações escaláveis.
- **Produtividade**: Nest.js é baseado em TypeScript, proporcionando uma experiência de desenvolvimento moderna e produtiva.
- **Integração**: Fácil integração com diversas bibliotecas e ferramentas do ecossistema Node.js.
- **Comunidade**: Forte comunidade e documentação abrangente, facilitando a resolução de problemas e a adoção de boas práticas.

#### Consequências
- **Positivas**:
  - Aumento da produtividade no desenvolvimento.
  - Código mais organizado e modular.
  - Melhor suporte para escalabilidade e manutenção.

- **Negativas**:
  - Curva de aprendizado inicial para desenvolvedores não familiarizados com Nest.js.
  - Dependência de um framework específico, o que pode requerer treinamento adicional para a equipe.

#### Ações Necessárias
1. **Treinamento da Equipe**: Proporcionar treinamento em Nest.js para a equipe de desenvolvimento.
2. **Configuração Inicial**: Configurar o ambiente de desenvolvimento com Nest.js.
3. **Desenvolvimento de Microserviços**: Iniciar o desenvolvimento dos microserviços utilizando Nest.js.
