- **Data**: 23 de julho de 2024
- **Status**: Proposto
- **Decisores**: Equipe de Arquitetura da Health&Med

#### Contexto
Para garantir a robustez, escalabilidade e disponibilidade do sistema de telemedicina, é necessário escolher uma plataforma de nuvem que ofereça uma infraestrutura confiável e uma ampla gama de serviços gerenciados.

#### Problema
Qual plataforma de nuvem deve ser utilizada para hospedar e executar o sistema, garantindo alta disponibilidade, segurança, escalabilidade e facilidade de integração com outras ferramentas e serviços?

#### Decisão
Optamos por utilizar a AWS Cloud para a execução do sistema.

#### Justificativa
- **Escalabilidade**: A AWS oferece recursos elásticos que permitem escalar a infraestrutura automaticamente conforme a demanda.
- **Alta Disponibilidade**: Serviços como Amazon EKS, RDS, e S3 são projetados para alta disponibilidade e redundância.
- **Segurança**: A AWS proporciona uma infraestrutura segura com uma vasta gama de serviços de segurança, incluindo IAM, KMS e AWS Shield.
- **Serviços Gerenciados**: A AWS oferece uma ampla variedade de serviços gerenciados, como Amazon EKS para Kubernetes, DocumentDB para MongoDB, e Amazon ECR para armazenamento de imagens Docker.
- **Integração**: A integração nativa entre diversos serviços da AWS simplifica a implementação e gestão da infraestrutura.
- **Conformidade**: A AWS possui certificações de conformidade que atendem a padrões globais de segurança e privacidade, essenciais para um sistema de saúde.

#### Consequências
- **Positivas**:
  - Escalabilidade automática e gestão eficiente de recursos.
  - Alta disponibilidade e redundância garantidas pelos serviços da AWS.
  - Segurança robusta e infraestrutura conforme padrões globais de segurança.
  - Redução do esforço de gerenciamento da infraestrutura através de serviços gerenciados.
  - Facilitação da integração com outras ferramentas e serviços.

- **Negativas**:
  - Dependência da AWS como fornecedor de nuvem.
  - Custos associados ao uso de serviços gerenciados, que podem aumentar conforme a utilização.
  - Curva de aprendizado para a equipe sobre os diversos serviços da AWS.

#### Ações Necessárias
1. **Configuração da Infraestrutura**: Configurar a infraestrutura na AWS utilizando serviços como VPC, EC2, EKS, RDS e S3.
2. **Migração de Serviços**: Migrar os microserviços e bancos de dados para a AWS, utilizando Amazon EKS e DocumentDB.
3. **Configuração de Segurança**: Implementar políticas de segurança utilizando IAM, KMS e AWS Shield.
4. **Monitoramento e Logging**: Configurar soluções de monitoramento e logging utilizando CloudWatch, Prometheus e ELK Stack.
5. **Treinamento da Equipe**: Proporcionar treinamento para a equipe de desenvolvimento e operações sobre os serviços da AWS.
6. **Documentação**: Documentar todas as configurações e procedimentos relacionados à infraestrutura da AWS.