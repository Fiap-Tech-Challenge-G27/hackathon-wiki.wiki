### ADR 2: Utilização de MongoDB (AWS DocumentDB) como Banco de Dados

- **Data**: 23 de julho de 2024
- **Status**: Proposto
- **Decisores**: Equipe de Arquitetura da Health&Med

#### Contexto
A necessidade de armazenar prontuários eletrônicos e dados de consultas de maneira eficiente, com alta disponibilidade e flexibilidade de esquema, é essencial para o sistema de telemedicina da Health&Med.

#### Problema
Como garantir a escalabilidade e flexibilidade no armazenamento de dados sensíveis do sistema de telemedicina?

#### Decisão
Optamos por utilizar MongoDB, instanciado através do AWS DocumentDB.

#### Justificativa
- **Flexibilidade de Esquema**: MongoDB permite armazenamento de dados semi-estruturados, facilitando a gestão de prontuários eletrônicos e documentos médicos.
- **Escalabilidade**: MongoDB possui suporte nativo para sharding, permitindo escalabilidade horizontal.
- **Alta Disponibilidade**: AWS DocumentDB oferece replicação automática e failover, garantindo alta disponibilidade dos dados.
- **Gerenciamento de Dados**: Facilidade na indexação e consulta de dados complexos, essencial para o prontuário eletrônico.

#### Consequências
- **Positivas**:
  - Alta flexibilidade e eficiência no armazenamento e recuperação de dados.
  - Escalabilidade horizontal que suporta crescimento de dados e usuários.
  - Alta disponibilidade e recuperação automática em caso de falhas.

- **Negativas**:
  - Custos associados ao uso do AWS DocumentDB.
  - Necessidade de configurar e gerenciar sharding e replicação.

#### Ações Necessárias
1. **Configuração do AWS DocumentDB**: Instanciar e configurar o MongoDB no AWS DocumentDB.
2. **Definição de Esquemas**: Definir os esquemas de dados para prontuários eletrônicos e outros documentos médicos.
3. **Implementação de Segurança**: Configurar segurança para o acesso e armazenamento de dados sensíveis conforme as melhores práticas.