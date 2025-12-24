
# Product Requirements Document (PRD) - HaruPonto

| Metadado | Detalhe |
| --- | --- |
| **Projeto** | HaruPonto (Sistema de Gestão de Jornada e Produtividade) |
| **Versão** | 1.0 (Planejamento) |
| **Dono do Produto** | HaruCode Tecnologia |
| **Plataformas** | iOS & Android (via React Native Expo) |
| **Status** | Especificação Técnica |

---

## 1. Visão Geral do Produto

O **HaruPonto** é uma aplicação móvel multiplataforma destinada ao controle de jornada, alocação de horas em projetos e gestão de presença da equipe HaruCode.

O projeto tem caráter de *Dogfooding* (uso interno da própria tecnologia), visando não apenas resolver o problema de descentralização do controle de horas, mas também servir como laboratório para tecnologias de **Geolocalização, Biometria e Inteligência Artificial** que poderão ser comercializadas posteriormente em projetos de clientes.

### 1.1. Objetivos Principais

1. **Centralização:** Unificar o registro de entrada, saída e pausas em uma interface mobile única.
2. **Visibilidade Gerencial:** Permitir que os sócios saibam, em tempo real, quem está ativo, quem está em pausa e quem está atuando remotamente vs. presencialmente.
3. **Alocação de Custos:** Vincular horas trabalhadas a projetos específicos (Ex: Cliente Kyotech, Projeto Integra) para cálculo de ROI.
4. **Conformidade Interna:** Criar uma cultura de registro de atividades para facilitar o faturamento e relatórios de desempenho.

---

## 2. Arquitetura e Stack Tecnológica

A escolha tecnológica prioriza o ecossistema JavaScript/TypeScript para reaproveitamento do *know-how* da equipe, com backend serveless para baixo custo de manutenção.

* **Frontend Mobile:** React Native com **Expo** (Managed Workflow).
* **Linguagem:** TypeScript.
* **Backend as a Service (BaaS):** **Supabase**.
* *Auth:* Autenticação e gestão de usuários.
* *Database:* PostgreSQL (com extensão PostGIS para dados geográficos).
* *Realtime:* Para painéis de gestão ao vivo.
* *Storage:* Armazenamento de avatares ou comprovantes.


* **Mapas & Localização:** `react-native-maps` e `expo-location`.
* **Gestão de Estado:** Zustand (pela simplicidade e performance) ou React Query (para cache e sync).
* **Integrações Externas (Fase 2):** OpenAI API (Resumo de atividades) e GitHub API (Vínculo de commits).

---

## 3. Requisitos Funcionais (Features)

### 3.1. Autenticação e Perfil

* **[RF-001] Login Seguro:** Autenticação via E-mail/Senha (Supabase Auth).
* **[RF-002] Biometria Local:** Integração com FaceID (iOS) e Fingerprint (Android) para login rápido (`expo-local-authentication`).
* **[RF-003] Perfil do Colaborador:** Edição de avatar, cargo e visualização de banco de horas acumulado.

### 3.2. Registro de Ponto (Core)

* **[RF-004] Bater Ponto (Check-in/Check-out):** Botão principal para registrar Entrada, Saída para Almoço, Volta do Almoço e Saída do Expediente.
* **[RF-005] Geolocalização Obrigatória:** O sistema deve capturar as coordenadas (Lat/Long) no momento do registro. Se o GPS estiver desligado, o registro é bloqueado.
* **[RF-006] Geofencing (Cerca Virtual):** O sistema deve comparar a localização do usuário com as coordenadas da sede da HaruCode.
* *Status Automático:* "Presencial" (se raio < 100m da sede) ou "Remoto" (se raio > 100m).


* **[RF-007] Modo Offline:** Caso sem internet, o app deve salvar o registro localmente (AsyncStorage) e sincronizar automaticamente quando a conexão for restabelecida (Queue System).

### 3.3. Gestão de Atividades e Projetos

* **[RF-008] Vínculo de Projeto:** Ao iniciar o dia ou retomar do almoço, o usuário pode selecionar em qual projeto está focado (Ex: "Projeto Integra", "Consultoria Kyotech", "Interno").
* **[RF-009] Diário de Bordo (Daily Log):** Campo de texto opcional no Check-out para descrever brevemente o que foi realizado.
* *Feature IA:* Botão "Gerar Resumo" que permite ao usuário falar (Speech-to-Text) e a IA formata o texto para o relatório.



### 3.4. Visibilidade e Gestão (Admin/Sócio)

* **[RF-010] Dashboard "Quem está on?":** Lista em tempo real mostrando todos os colaboradores e seus status atuais (Online, Almoço, Offline) e local (Casa/Escritório).
* **[RF-011] Timeline Pessoal:** O usuário visualiza seus registros do dia e o total de horas trabalhadas vs. meta diária (ex: 8h).
* **[RF-012] Relatórios Exportáveis:** Geração de PDF/CSV com o espelho de ponto mensal e alocação de horas por projeto para faturamento.

---

## 4. Requisitos Não-Funcionais (Qualidade)

* **[RNF-001] Performance:** O tempo de abertura do app até a possibilidade de bater o ponto deve ser inferior a 3 segundos.
* **[RNF-002] Precisão:** A margem de erro do GPS aceitável é de até 50 metros.
* **[RNF-003] Segurança de Dados:** Implementação de RLS (Row Level Security) no Supabase. Um usuário comum jamais pode ler ou editar os registros de outro usuário (apenas Admins).
* **[RNF-004] Feedback Tátil:** Uso de Haptics (`expo-haptics`) em todas as interações de sucesso/erro para confirmação física da ação.
* **[RNF-005] Anti-Fraude Básico:** O app deve verificar se a data/hora do dispositivo é automática. Se for manual, bloqueia o registro para evitar manipulação de horário.

---

## 5. Modelo de Dados (Esboço PostgreSQL)

### Tabela: `profiles`

Estende a tabela `auth.users` do Supabase.

* `id` (uuid, PK)
* `full_name` (text)
* `role` (enum: 'dev', 'admin', 'sales')
* `avatar_url` (text)
* `hourly_rate` (numeric - para cálculo de custo interno)

### Tabela: `projects`

* `id` (int, PK)
* `name` (text) - Ex: "HaruCode Internal", "Kyotech"
* `active` (boolean)

### Tabela: `time_entries`

* `id` (bigint, PK)
* `user_id` (uuid, FK)
* `project_id` (int, FK - nullable)
* `type` (enum: 'IN', 'LUNCH_OUT', 'LUNCH_IN', 'OUT')
* `timestamp` (timestamptz)
* `location` (geography POINT)
* `location_label` (enum: 'OFFICE', 'REMOTE')
* `device_info` (jsonb - Modelo do celular, OS, versão do app)
* `notes` (text - Diário de bordo)
* `is_manual_edit` (boolean - flag se foi ajustado por admin)

---

## 6. UX/UI Guidelines (Identidade HaruCode)

* **Tema:** Dark Mode predominante (foco em economia de bateria e estética dev).
* **Paleta:**
* Primária: Roxo Profundo (identidade visual HaruCode/Rocketseat vibes).
* Ação (Bater Ponto): Gradiente vibrante.
* Sucesso: Verde Esmeralda.
* Atenção: Amarelo Ocre.


* **Tipografia:** Fontes Sans-serif modernas (Inter ou Roboto).
* **Componentes:** Botões grandes e acessíveis (thumb-friendly). Mapas estilizados (Dark Map Style do Google/Apple).

---

## 7. Roadmap de Implementação

### Fase 1: MVP (Semana 1-2)

* Setup Expo + Supabase.
* Autenticação básica.
* Registro de Ponto com GPS (sem offline, sem projetos).
* Listagem simples "Meu Histórico".

### Fase 2: Gestão (Semana 3-4)

* Implementação de RLS e Roles (Admin vs User).
* Dashboard "Quem está on?".
* Associação de registros a Projetos.
* Lógica de Geofencing (Escritório vs Remoto).

### Fase 3: Refinamento & IA (Mês 2)

* Modo Offline robusto (Queue de sincronização).
* Feature de IA: "Gerar resumo do dia" baseado nos tickets do Jira/Github (Integração).
* Notificações Push (Lembrete de bater ponto).

---

## 8. Considerações Finais

Este software é de propriedade intelectual da **HARUCODE SOLUCOES TECNOLOGICAS LTDA**. Embora sirva para controle de produtividade, para fins de conformidade com a **Portaria 671 do MTE**, este sistema deve ser classificado internamente como "Controle de Atividade e Projetos" (REP-A ou P), devendo ser validado pelo departamento jurídico/contábil caso substitua integralmente o controle de ponto oficial.