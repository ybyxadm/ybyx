
# Vetinos
## Gestão veterinária preparada para crescer.

**Uma plataforma para clínicas, hospitais e redes veterinárias.**

O Vetinos é um sistema de gestão veterinária em desenvolvimento, projetado para atender desde uma clínica independente até organizações com várias unidades.

Sua arquitetura prevê cadastros compartilhados dentro de cada organização, operação independente por unidade e administração centralizada para gestores autorizados.

**Uma clínica hoje. Uma rede amanhã.**

---

## 1. O que o Vetinos pretende oferecer

A plataforma está sendo desenvolvida em módulos integrados:

- Cadastro de organizações e unidades.
- Cadastro de tutores e pacientes.
- Atendimento e prontuário veterinário.
- Consulta e anamnese.
- Prescrição e emissão de receitas em PDF.
- Lançamento de serviços.
- Internamento e evolução clínica.
- Vacinação.
- Estoque e medicamentos.
- Módulo Calculadora de Doses.
- Caixa e financeiro.
- Gestão de colaboradores e permissões.
- Treinamento e capacitação de funcionários.
- Assinatura eletrônica/digital e gestão documental.
- Monitoramento de transfusão sanguínea.
- Relatórios e indicadores.
- Painel administrativo MASTER.

Os módulos serão disponibilizados gradualmente, conforme forem implementados e validados.

## 2. Arquitetura multiempresa e multiunidade

O Vetinos será estruturado em três níveis:

**Organização:** representa a clínica, hospital ou rede contratante.

**Unidade:** representa cada estabelecimento pertencente à organização.

**Usuário:** colaborador com permissões definidas para a organização e suas unidades.

Tutores e pacientes terão cadastro centralizado dentro da organização. Os módulos deverão utilizar esses mesmos registros, evitando duplicidade.

Estoque, caixa e rotinas operacionais poderão ser independentes por unidade, enquanto gestores autorizados poderão consultar indicadores consolidados.

O isolamento entre organizações é obrigatório.

## 3. Prioridades de desenvolvimento

A primeira etapa será construir a base de dados e os cadastros fundamentais:

1. Organização e unidades.
2. Tutores.
3. Pacientes.
4. Atendimento.
5. Internamento e demais módulos operacionais.

O atendimento é uma das prioridades centrais e deverá contemplar:

- Consulta.
- Anamnese.
- Registro clínico.
- Criação de receita.
- Exportação da receita em PDF.
- Lançamento de serviços.

Os módulos seguintes deverão se integrar aos cadastros e serviços já existentes.

## 4. Ambientes do sistema

O sistema terá dois ambientes independentes, cada um com seu próprio projeto Firebase e seus próprios dados:

| Ambiente | Endereço | Projeto Firebase | Finalidade |
|---|---|---|---|
| Desenvolvimento (DEV) | https://dev-vetinos.web.app | `dev-vetinos` | Desenvolvimento, testes e validações |
| Sistema oficial (PRD) | https://appvetinos.web.app | `app-vetinos` | Operação real das organizações |

Não haverá um terceiro ambiente HML/TESTES. Os testes funcionais, de integração e de segurança serão realizados no DEV, utilizando dados fictícios ou preparados especificamente para testes. O PRD será preservado para operação real.

O site institucional é independente do sistema:

| Finalidade | Endereço desejado | Projeto Firebase desejado |
|---|---|---|
| Site institucional | https://vetinos.web.app | `web-vetinos` |

**Pendência de infraestrutura institucional:** a consulta atual do Firebase mostrou o Hosting site `vetinos` associado ao projeto `app-vetinos`, enquanto o projeto `web-vetinos` possui o Hosting site `web-vetinos.web.app`. A associação efetiva do endereço institucional desejado ao projeto `web-vetinos` deverá ser resolvida antes de qualquer publicação. Não presumir que essa associação já foi corrigida.

O código-fonte do sistema será mantido em um único projeto local, com configurações específicas para DEV e PRD.
## 5. Segurança e integridade dos dados

O sistema deverá:

- Isolar os dados de cada organização.
- Controlar permissões por usuário e unidade.
- Proteger informações clínicas e administrativas.
- Validar operações antes de confirmar gravações.
- Registrar erros relevantes.
- Disponibilizar mecanismos de backup e recuperação.
- Evitar perda, duplicação ou alteração indevida de registros.

**Regra de gravação:** o sistema somente poderá informar que um registro foi salvo após receber confirmação efetiva do banco de dados.

Quando uma gravação falhar, o usuário deverá receber uma mensagem informando que o registro não foi salvo e orientando a contatar o responsável pelo sistema.

O administrador deverá receber um alerta para verificar a ocorrência.

Não haverá mensagem fictícia de sucesso nem tentativa silenciosa de salvar posteriormente.

## 6. Monitoramento da infraestrutura

Está planejado um monitoramento centralizado no painel MASTER, responsável por acompanhar:

- Leituras e gravações.
- Exclusões.
- Armazenamento.
- Transferência de dados.
- Erros de comunicação.
- Indisponibilidade dos serviços.
- Consumo e custos de infraestrutura.

O planejamento prevê níveis de atenção em 50%, 70%, 90% e 100%, com medidas proporcionais ao risco.

Operações essenciais deverão receber prioridade, sem comprometer a integridade dos dados.

Os testes controlados de indisponibilidade serão realizados exclusivamente no ambiente DEV, com dados fictícios. Não realizar testes destrutivos no PRD.

## 7. Apresentação comercial

A apresentação comercial será disponibilizada no próprio site do Vetinos, utilizando o documento de apresentação comercial como referência.

Os planos e condições comerciais ainda estão em formação. A configuração futura deverá permitir administração pelo painel MASTER.

## 8. Documentação oficial

Este projeto possui três documentos principais:

| Documento | Responsabilidade |
|---|---|
| `README.md` | Apresentação e visão geral |
| `PLANO-DE-DESENVOLVIMENTO.md` | Etapas, prioridades e evolução |
| `INSTRUCOES-IA.md` | Regras obrigatórias de desenvolvimento |

A leitura dos três documentos é obrigatória antes de qualquer trabalho de desenvolvimento.

## 9. Tecnologias

Tecnologias identificadas na documentação atual:

- React.
- Vite.
- Firebase Authentication.
- Cloud Firestore.
- GitHub.

A arquitetura e as tecnologias deverão ser confirmadas no código atual antes de qualquer alteração.

## 10. Status do projeto

O Vetinos está em desenvolvimento.

A existência de um módulo no planejamento não significa que ele esteja implementado ou validado.

O andamento, as pendências e os critérios de conclusão deverão ser acompanhados no arquivo `PLANO-DE-DESENVOLVIMENTO.md`.

---

**Vetinos — Sua clínica evolui. Sua gestão acompanha.**

Repositórios em : https://github.com/ybyxadm
site institucional git: https://ybyxadm.github.io/web.vetinos/
site sistema git: https://ybyxadm.github.io/web.vetinos/

Endereços definidos:
- Sistema DEV: https://dev-vetinos.web.app — Firebase `dev-vetinos`.
- Sistema oficial PRD: https://appvetinos.web.app — Firebase `app-vetinos`.
- Site institucional: https://vetinos.web.app — projeto Firebase desejado `web-vetinos` (vinculação pendente de conferência).
