- **Data**: 23 de julho de 2024
- **Status**: Proposto
- **Decisores**: Equipe de Arquitetura da Health&Med

#### Contexto
A adoção de práticas de Integração Contínua (CI) e Entrega Contínua (CD) é crucial para garantir a qualidade e a agilidade no desenvolvimento e implantação dos microserviços. Uma ferramenta de CI/CD deve ser escolhida para automatizar o build, teste e deploy dos microserviços.

#### Problema
Como implementar uma pipeline de CI/CD que seja robusta, fácil de usar e bem integrada com o fluxo de trabalho da equipe de desenvolvimento?

#### Decisão
Optamos por utilizar o GitHub Actions para a estrutura de CI/CD do projeto.

#### Justificativa
- **Integração Nativa**: GitHub Actions oferece integração nativa com o GitHub, facilitando a configuração e gestão de pipelines diretamente no repositório de código.
- **Automação**: Permite a automação de processos de build, teste e deploy de maneira eficiente.
- **Flexibilidade**: Oferece grande flexibilidade para criar workflows personalizados através de arquivos YAML.
- **Escalabilidade**: Suporta execução paralela de jobs, o que acelera o processo de CI/CD.
- **Marketplace**: Disponibilidade de um vasto número de ações reutilizáveis no GitHub Marketplace, reduzindo o esforço de configuração.
- **Comunidade e Suporte**: Forte comunidade e suporte, facilitando a resolução de problemas e a adoção de boas práticas.

#### Consequências
- **Positivas**:
  - Integração direta com o repositório GitHub, simplificando o fluxo de trabalho.
  - Automação eficiente dos processos de build, teste e deploy.
  - Flexibilidade para personalizar pipelines conforme as necessidades do projeto.
  - Aceleração do ciclo de desenvolvimento com execução paralela de jobs.

- **Negativas**:
  - Curva de aprendizado inicial para configuração de workflows no GitHub Actions.
  - Limitações de uso gratuito que podem resultar em custos adicionais dependendo do volume de execuções.

#### Ações Necessárias
1. **Configuração Inicial**: Configurar repositórios do GitHub para utilizar GitHub Actions.
2. **Desenvolvimento de Workflows**: Criar arquivos YAML para definir os workflows de CI/CD, incluindo etapas de build, teste e deploy.
3. **Integração com Kubernetes**: Configurar os workflows para integrar com o Amazon EKS, automatizando o deploy dos contêineres Docker.
4. **Monitoramento e Notificações**: Implementar notificações e monitoramento para falhas e sucessos nos workflows de CI/CD.
5. **Documentação e Treinamento**: Documentar o processo de configuração e fornecer treinamento para a equipe de desenvolvimento sobre como utilizar e modificar os workflows no GitHub Actions.