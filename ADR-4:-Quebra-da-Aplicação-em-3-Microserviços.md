### ADR 4: Quebra da Aplicação em 3 Microserviços

- **Data**: 23 de julho de 2024
- **Status**: Proposto
- **Decisores**: Equipe de Arquitetura da Health&Med

#### Contexto
A aplicação de telemedicina da Health&Med deve ser desenvolvida de maneira modular para garantir escalabilidade, manutenibilidade e facilidade de implementação de novas funcionalidades.

#### Problema
Como dividir a aplicação em microserviços de forma que atenda aos requisitos funcionais e permita uma gestão eficiente e escalável?

#### Decisão
Dividimos a aplicação em três microserviços: gestão de médicos, gestão de consultas e gestão de pacientes.

#### Justificativa
- **Gestão de Médicos**:
  - Funcionalidades: Autenticação de médicos, cadastro e edição de horários disponíveis, aceitação e recusa de consultas.
  - Benefícios: Facilita a gestão de dados específicos dos médicos e suas agendas.
- **Gestão de Consultas**:
  - Funcionalidades: Agendamento de consultas, criação de links para teleconsulta, cancelamento de consultas.
  - Benefícios: Centraliza o gerenciamento de consultas, tornando mais fácil a aplicação de regras de negócio e otimizações.
- **Gestão de Pacientes**:
  - Funcionalidades: Autenticação de pacientes, busca por médicos, gerenciamento de prontuário eletrônico, upload e compartilhamento de documentos médicos.
  - Benefícios: Focaliza a gestão de dados e interações dos pacientes, permitindo um atendimento personalizado e seguro.

#### Consequências
- **Positivas**:
  - Melhor organização e separação de responsabilidades.
  - Facilita a escalabilidade de componentes individuais conforme a demanda.
  - Simplificação da manutenção e desenvolvimento de novas funcionalidades.

- **Negativas**:
  - Aumento da complexidade na comunicação entre microserviços.
  - Necessidade de implementar mecanismos de autenticação e autorização distribuídos.
  - Gerenciamento mais complexo da infraestrutura.

#### Ações Necessárias
1. **Definição das Interfaces**: Definir as interfaces de comunicação entre os microserviços.
2. **Implementação dos Microserviços**: Desenvolver os microserviços de gestão de médicos, gestão de consultas e gestão de pacientes.
3. **Integração e Testes**: Implementar a integração entre os microserviços e realizar testes de funcionalidade e carga.