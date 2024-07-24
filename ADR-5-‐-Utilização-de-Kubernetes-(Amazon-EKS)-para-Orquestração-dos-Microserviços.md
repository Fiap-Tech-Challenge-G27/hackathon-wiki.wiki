- **Data**: 23 de julho de 2024
- **Status**: Proposto
- **Decisores**: Equipe de Arquitetura da Health&Med

#### Contexto
Com a adoção de uma arquitetura de microserviços, torna-se necessário utilizar uma plataforma de orquestração robusta para gerenciar a implantação, escalabilidade e operação dos microserviços de forma eficiente.

#### Problema
Como gerenciar e orquestrar os microserviços de forma eficiente, garantindo alta disponibilidade, escalabilidade e facilidade de gerenciamento?

#### Decisão
Optamos por utilizar Kubernetes, através do Amazon Elastic Kubernetes Service (EKS), para a orquestração dos microserviços.

#### Justificativa
- **Automação e Orquestração**: Kubernetes facilita a automação da implantação, atualização e escalabilidade dos microserviços.
- **Escalabilidade**: Kubernetes permite escalar os microserviços de acordo com a demanda de forma automática.
- **Alta Disponibilidade**: Amazon EKS oferece alta disponibilidade com gerenciamento de cluster distribuído e failover.
- **Integração com AWS**: Utilizando Amazon EKS, podemos aproveitar a integração nativa com outros serviços da AWS, como VPC, IAM, e ALB.
- **Comunidade e Suporte**: Kubernetes possui uma comunidade ativa e suporte robusto, o que facilita a adoção de melhores práticas e resolução de problemas.

#### Consequências
- **Positivas**:
  - Melhor gerenciamento de recursos e escalabilidade automática.
  - Maior confiabilidade e disponibilidade dos serviços.
  - Simplificação da implantação e gerenciamento de microserviços.

- **Negativas**:
  - Curva de aprendizado para configuração e gerenciamento de Kubernetes.
  - Custos adicionais associados ao uso do Amazon EKS.
  - Necessidade de monitoramento e ajustes contínuos para otimização.

#### Ações Necessárias
1. **Configuração do Cluster EKS**: Configurar o cluster Kubernetes utilizando o Amazon EKS.
2. **Desenvolvimento de Manifests**: Criar arquivos de configuração (manifests) para a implantação dos microserviços no Kubernetes.
3. **Implementação de CI/CD**: Configurar pipelines de CI/CD para automação de deploys e atualizações utilizando ferramentas como Jenkins ou GitLab CI/CD.
4. **Monitoramento e Logging**: Implementar soluções de monitoramento e logging para Kubernetes, como Prometheus e ELK Stack.
5. **Treinamento da Equipe**: Proporcionar treinamento para a equipe de desenvolvimento e operações sobre Kubernetes e EKS.