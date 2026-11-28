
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

## 4. Ambientes e arquitetura de publicação

O sistema Vetinos terá dois ambientes independentes, com projetos Firebase e dados separados:

| Ambiente | Endereço | Projeto Firebase | Finalidade |
|---|---|---|---|
| Desenvolvimento (DEV) | https://dev-vetinos.web.app | `dev-vetinos` | Desenvolvimento, testes e validações |
| Sistema oficial (PRD) | https://appvetinos.web.app | `app-vetinos` | Operação real |

Não haverá ambiente HML separado. Os testes serão realizados no DEV com dados fictícios ou preparados para testes.

O site institucional e o sistema oficial são aplicações distintas, mas poderão utilizar **sites Hosting diferentes dentro do mesmo projeto Firebase de produção**. Essa é a arquitetura desejada para o Vetinos: um projeto Firebase oficial com múltiplos Hosting sites, mantendo o sistema e o site institucional separados por destino, configuração e diretório de publicação.

A identificação exata dos Hosting sites, targets, diretórios de publicação e associação de domínios deverá ser confirmada na configuração Firebase vigente antes de qualquer deploy. Não presumir IDs, não criar targets por suposição e não publicar enquanto houver divergência de associação.

O código-fonte do sistema permanecerá em um projeto local principal, com configurações explícitas para DEV e PRD. A publicação institucional poderá utilizar a mesma infraestrutura de produção, sem misturar os arquivos publicados do site com os arquivos do sistema.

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


## 11. Governança do código, GitHub e comando global

O computador local do usuário é a fonte oficial de trabalho. O GitHub funciona como espelho remoto do conteúdo aprovado e existente no PC, não como fonte automática para sobrescrever o ambiente local.

- O fluxo normal de sincronização é PC → GitHub.
- Alterações remotas não serão baixadas automaticamente para substituir arquivos locais.
- O espelhamento poderá incluir arquivos e pastas do projeto, respeitando regras explícitas de exclusão para dependências, caches, artefatos temporários, credenciais, tokens, senhas, chaves privadas e demais segredos.
- Repositórios poderão ser públicos ou privados conforme decisão do proprietário. Tornar um repositório privado não substitui a obrigação de excluir segredos.
- O Firebase será publicado diretamente a partir do PC. GitHub Pages e GitHub Actions não serão utilizados como mecanismo de publicação do Vetinos.
- Antes de sincronizações que removam ou substituam conteúdo remoto, deverá haver prévia do destino, resumo das diferenças e confirmação explícita.
- Não executar force push, limpeza remota, commit, push ou deploy sem autorização explícita.
- A ferramenta global PowerShell `pb` será compartilhada entre projetos, mas cada projeto terá configuração própria para identificar repositório, ambientes Firebase, Hosting sites/targets e diretórios de build.
- `pb dev` publica somente os destinos DEV configurados; `pb app` publica os destinos oficiais configurados; `pb site` publica somente o institucional quando configurado; `pb git` sincroniza o espelho local com o GitHub; `pb status` apresenta o contexto e estado; `pb help` exibe a ajuda.
- Um comando poderá publicar mais de um Hosting site quando isso estiver explicitamente configurado. A seleção de destinos nunca será inferida apenas pelo nome da pasta.
- O comando deverá detectar a configuração do projeto pela pasta atual ou por diretório pai, recusar execução fora de um projeto reconhecido e proteger o PRD com confirmação.
- A configuração global define o comportamento do comando; a configuração local define os destinos específicos de cada projeto. Nenhum ID Firebase ou Hosting poderá ser inventado.
