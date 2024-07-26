A infraestrutura cloud do sistema Health & Med foi projetada para oferecer um serviço robusto, escalável e seguro, atendendo aos requisitos de telemedicina e gerenciamento de prontuários eletrônicos. A seguir, detalhamos os componentes e o funcionamento dessa arquitetura baseada na AWS (Amazon Web Services).

#### Componentes da Infraestrutura

1. **Web Client**
   - Interface usada por médicos e pacientes para acessar o sistema de telemedicina e prontuários eletrônicos.

2. **AWS API Gateway**
   - Ponto de entrada para todas as requisições de API, gerenciando e roteando-as para os serviços backend apropriados.

3. **Application Load Balancer (ALB)**
   - Distribui o tráfego de rede recebido do API Gateway entre as várias instâncias do backend no cluster EKS.

4. **VPC (Virtual Private Cloud)**
   - Isola a rede para os recursos implantados, garantindo segurança e controle sobre o tráfego de rede.

5. **EKS Cluster (Amazon Elastic Kubernetes Service)**
   - Gerencia contêineres em um cluster Kubernetes, permitindo desenvolvimento, implantação e escalabilidade de aplicações containerizadas.

6. **Namespace: back-end**
   - Organiza e isola os recursos usados para o backend dentro do cluster EKS.

7. **EC2 Instances (Instâncias EC2)**
   - Executam os pods Kubernetes, que hospedam os contêineres Docker onde a aplicação está em execução.

8. **DocumentDB (Amazon DocumentDB)**
   - Serviço de banco de dados gerenciado, compatível com MongoDB, usado para armazenar dados críticos como informações de pacientes e prontuários eletrônicos.

9. **AWS Secrets Manager**
   - Gerencia e protege informações sensíveis, como credenciais de banco de dados e outras chaves secretas usadas pela aplicação.

#### Fluxo de Operação

1. **Web Client** (utilizado por médicos e pacientes) envia requisições através da internet.
2. As requisições são direcionadas ao **AWS API Gateway**, que as encaminha para o **Application Load Balancer (ALB)**.
3. O **ALB** distribui o tráfego para as instâncias EC2 no **EKS Cluster**, onde a aplicação backend está rodando em contêineres dentro de pods.
4. Esses pods se comunicam com o **DocumentDB** para operações de leitura e escrita de dados.
5. O **AWS Secrets Manager** é utilizado para recuperar e gerenciar credenciais e outras informações sensíveis necessárias para o funcionamento seguro da aplicação.

#### Justificativas das Escolhas Técnicas

- **Alta Disponibilidade**: A utilização de ALB e EKS garante que o sistema esteja disponível 24/7, essencial para o setor de saúde.
- **Escalabilidade**: O EKS permite a fácil escalabilidade dos pods conforme a demanda aumenta, suportando até 20.000 usuários simultâneos.
- **Segurança**: O uso do AWS Secrets Manager para gerenciamento seguro de credenciais e a implementação de VPC para isolamento de rede atendem às melhores práticas de segurança da informação.

### Desenho de arquitetura

![](https://github.com/Fiap-Tech-Challenge-G27/hackathon-wiki/blob/main/Hackathon-Infraestrutura.drawio.png?raw=true)