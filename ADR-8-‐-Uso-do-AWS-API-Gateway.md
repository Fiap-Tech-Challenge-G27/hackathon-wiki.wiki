**Data:** 26 de julho de 2024  
**Status:** Proposto  
**Decisores:** Equipe de Arquitetura da Health & Med

#### Contexto
Com a necessidade de uma arquitetura robusta e escalável para o sistema Health & Med, que inclui telemedicina e gerenciamento de prontuários eletrônicos, é fundamental utilizar uma solução que gerencie e roteie as requisições de maneira eficiente.

#### Problema
Como gerenciar e rotear as requisições HTTP/HTTPS entre o cliente web e os serviços backend, garantindo alta disponibilidade, escalabilidade e segurança?

#### Decisão
Optamos por utilizar o **AWS API Gateway** como ponto de entrada para todas as requisições de API no sistema Health & Med.

#### Justificativa

1. **Gestão de Tráfego**
   - O AWS API Gateway pode gerenciar milhares de requisições simultâneas, garantindo que o sistema possa escalar para atender a demanda de até 20.000 usuários simultâneos.

2. **Segurança**
   - Oferece funcionalidades de segurança integradas, como autenticação, autorização, e proteção contra ataques DDoS. Isso é crucial para a proteção de dados sensíveis de pacientes e prontuários eletrônicos.

3. **Monitoramento e Logging**
   - Possui integração com o Amazon CloudWatch, permitindo monitoramento detalhado e logging das requisições. Isso facilita a detecção e resolução de problemas em tempo real.

4. **Facilidade de Integração**
   - Integra-se facilmente com outros serviços da AWS, como o AWS Lambda, Amazon EC2 e AWS Elastic Beanstalk, permitindo a construção de arquiteturas serverless ou híbridas.

5. **Escalabilidade**
   - O API Gateway pode escalar automaticamente para atender a aumentos na demanda sem intervenção manual, o que é essencial para a disponibilidade contínua do sistema de telemedicina.

6. **Desempenho**
   - Proporciona baixa latência na entrega das requisições, melhorando a experiência do usuário final.

#### Consequências

**Positivas:**

- Melhor gerenciamento de tráfego e segurança.
- Maior confiabilidade e disponibilidade dos serviços.
- Simplificação na integração com outros serviços AWS.
- Escalabilidade automática conforme a demanda aumenta.

**Negativas:**

- Custos adicionais associados ao uso do AWS API Gateway.
- Dependência dos serviços AWS, o que pode dificultar uma eventual migração para outra plataforma cloud.
- Necessidade de configuração inicial e gerenciamento contínuo.

#### Ações Necessárias

1. **Configuração do AWS API Gateway:**
   - Configurar o API Gateway para gerenciar e rotear as requisições do cliente web para o backend.

2. **Configuração de Segurança:**
   - Implementar políticas de autenticação e autorização para proteger as APIs.

3. **Integração com ALB e EKS:**
   - Integrar o API Gateway com o Application Load Balancer e o cluster EKS para distribuir o tráfego.

4. **Monitoramento e Logging:**
   - Configurar o Amazon CloudWatch para monitorar e registrar as requisições e respostas.

5. **Treinamento da Equipe:**
   - Proporcionar treinamento para a equipe de desenvolvimento e operações sobre o uso e configuração do AWS API Gateway.
