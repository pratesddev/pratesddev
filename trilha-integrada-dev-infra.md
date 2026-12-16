# 🚀 Trilha Integrada de Estudos — Desenvolvimento, Infraestrutura e Cloud

**Objetivo:** construir uma formação progressiva que una desenvolvimento de software, administração de sistemas, infraestrutura moderna, Cloud, DevOps e SRE — do desenvolvimento de uma aplicação até sua publicação, operação e sustentação.

> A trilha consolida os conteúdos dos roteiros de DEV e Infraestrutura. A sequência é orientativa: avance quando conseguir explicar os conceitos e concluir as práticas propostas, não apenas quando terminar de assistir às aulas.

## Como utilizar

1. Estude os fundamentos de cada etapa e registre suas anotações.
2. Faça os laboratórios e projetos antes de avançar.
3. Versione códigos, configurações e documentação no GitHub.
4. Mantenha os status atualizados: ✅ Concluído · 🟡 Em andamento · ⏳ Planejado.
5. Certificações são opcionais e devem acompanhar a experiência prática. Confira valores e disponibilidade nos sites oficiais.

## Visão geral

| # | Etapa | Foco | Status |
|---|---|---|---|
| 01 | Fundamentos, Git, Linux e redes | Base comum | 🟡 Em andamento |
| 02 | HTML e CSS | Interfaces web | 🟡 Em andamento |
| 03 | JavaScript | Programação e browser | ⏳ Planejado |
| 04 | Node.js, APIs e bancos de dados | Back-end | ⏳ Planejado |
| 05 | Redes avançadas e administração Linux | Sistemas e conectividade | 🟡 Em andamento |
| 06 | React | Front-end moderno | ⏳ Planejado |
| 07 | Virtualização, armazenamento e datacenter | Infraestrutura local | ⏳ Planejado |
| 08 | Next.js e aplicações full-stack | Integração DEV | ⏳ Planejado |
| 09 | Cloud e infraestrutura como código | Infraestrutura automatizada | ⏳ Planejado |
| 10 | Docker, Kubernetes e GitOps | Plataformas e orquestração | ⏳ Planejado |
| 11 | CI/CD, observabilidade e SRE | Entrega e operação | ⏳ Planejado |
| 12 | Segurança, continuidade e gestão | Confiabilidade e governança | ⏳ Planejado |
| 13 | Projeto integrador | Aplicação + infraestrutura | ⏳ Planejado |

> **Sobre a ordem:** Linux, Git e redes começam cedo porque sustentam tanto o desenvolvimento quanto a infraestrutura. Redes e Linux são aprofundados novamente na etapa 05. React e Next.js vêm depois de JavaScript e dos fundamentos de back-end. Virtualização e datacenter são estudados antes de Cloud e Kubernetes para construir uma visão clara da infraestrutura.

---

## 01. Fundamentos de TI, Git, Linux e redes

**Objetivo:** compreender os componentes básicos de um ambiente computacional e adquirir ferramentas de trabalho que serão utilizadas ao longo de toda a trilha.

### Conteúdo
- Hardware: CPU, memória, armazenamento, placa-mãe, BIOS/UEFI e componentes de servidores.
- Sistemas operacionais, processos, arquivos e noções de binário e hexadecimal.
- Git e GitHub: repositórios, commits, branches, merge, pull requests, issues e `.gitignore`.
- Terminal Linux, sistema de arquivos, usuários, grupos e permissões.
- Conceitos iniciais de redes: OSI, TCP/IP, IPv4, DNS, DHCP, gateway e portas.
- Boas práticas de documentação e organização de repositórios.

### Prática
- Criar e manter um repositório de estudos no GitHub.
- Instalar Linux em máquina virtual.
- Praticar comandos essenciais de terminal e Git.
- Identificar configurações de rede e testar conectividade.
- Registrar comandos, erros encontrados e soluções.

### Recursos e certificações sugeridos
- Cisco Networking Academy — Introduction to IT e Networking Basics.
- Linux Foundation — Introduction to Linux.
- Microsoft Learn.
- GitHub Skills.
- CompTIA A+ (opcional).

---

## 02. HTML e CSS

**Objetivo:** construir interfaces web semânticas, acessíveis e responsivas.

### Conteúdo
- HTML semântico: `header`, `nav`, `main`, `section`, `article`, `footer` e formulários.
- Acessibilidade básica: labels, textos alternativos e ARIA quando necessário.
- CSS moderno: seletores, cascata, especificidade e variáveis.
- Flexbox e Grid.
- Responsividade, mobile-first e media queries.
- Unidades modernas, pseudo-classes, pseudo-elementos e animações.

### Prática
1. Página de perfil ou portfólio.
2. Landing page responsiva.
3. Formulário estilizado e tabela de dados.
4. Reprodução de uma interface simples.

### Recursos e certificações sugeridos
- freeCodeCamp — Responsive Web Design.
- MDN Web Docs.

---

## 03. JavaScript

**Objetivo:** dominar a linguagem e os fundamentos de programação antes de adotar frameworks.

### Conteúdo
- Variáveis, tipos, operadores, condicionais e laços.
- Funções, escopo, hoisting e arrow functions.
- Arrays e objetos; `map`, `filter`, `reduce` e `find`.
- DOM, eventos e manipulação de elementos.
- Assincronismo: callbacks, Promises e `async/await`.
- Fetch API, JSON e consumo de APIs.
- Módulos, destructuring, spread/rest, template literals e optional chaining.
- `localStorage`, `sessionStorage` e tratamento de erros.

### Prática
- Calculadora ou conversor.
- To-do list com operações CRUD e `localStorage`.
- Aplicação que consome uma API pública.
- Quiz ou jogo simples.

### Recursos e certificações sugeridos
- freeCodeCamp — JavaScript Algorithms and Data Structures.
- MDN Web Docs.

---

## 04. Node.js, APIs e bancos de dados

**Objetivo:** compreender o ambiente de execução JavaScript no servidor e desenvolver serviços para aplicações.

### Conteúdo
- Node.js, event loop, NPM e `package.json`.
- Módulos nativos e de terceiros.
- Express: rotas, middlewares e tratamento de erros.
- APIs REST e operações CRUD.
- Persistência: começar com JSON ou SQLite e avançar para PostgreSQL ou MongoDB.
- Autenticação básica, JWT e variáveis de ambiente.
- Estrutura de pastas, validação e organização de aplicações.
- Noções de segurança no desenvolvimento de APIs.

### Prática
- API de tarefas.
- API de blog com posts e comentários.
- Cadastro e autenticação de usuários.
- Documentar endpoints e instruções para executar a API.

### Recursos e certificações sugeridos
- Documentação oficial do Node.js e Express.
- freeCodeCamp — Back End Development and APIs.
- Meta Back-End Developer Professional Certificate (opcional).

---

## 05. Redes avançadas e administração Linux

**Objetivo:** aprofundar os conhecimentos necessários para administrar servidores e diagnosticar problemas de conectividade.

### Conteúdo de redes
- OSI e TCP/IP em maior profundidade.
- IPv4, IPv6, CIDR, VLSM e sub-redes.
- Ethernet, switching, VLANs, trunking e STP.
- Roteamento estático, OSPF e noções de BGP.
- DNS, DHCP, NAT, firewall e VPN.
- Redundância: LACP e VRRP.
- Topologias de datacenter: leaf-spine e VXLAN.

### Conteúdo Linux e servidores
- Usuários, grupos, permissões, processos e serviços com systemd.
- Pacotes, logs, cron e gerenciamento de armazenamento.
- Rede no Linux: `ip`, `ss`, firewalls e ferramentas de diagnóstico.
- SSH, chaves, hardening básico e atualização de sistemas.
- Shell script com Bash e introdução a Python.
- Hardware de servidores: BMC/iDRAC/iLO, RAID, fontes redundantes e firmware.

### Prática
- Simular redes com Cisco Packet Tracer, GNS3 ou EVE-NG.
- Configurar VLANs, roteamento e DHCP.
- Analisar tráfego com Wireshark.
- Instalar Ubuntu Server ou Rocky/AlmaLinux em VM.
- Publicar serviços como Nginx e automatizar tarefas com scripts.

### Recursos e certificações sugeridos
- Cisco Networking Academy.
- Wireshark e Cisco Packet Tracer.
- Linux Journey e OverTheWire Bandit.
- CCNA ou CompTIA Network+ (escolher uma).
- RHCSA ou CompTIA Linux+ (escolher uma).

---

## 06. React

**Objetivo:** criar interfaces componentizadas e aplicações front-end que consomem APIs.

### Conteúdo
- JSX e componentes funcionais.
- Props, state e `useState`.
- `useEffect`, listas e keys.
- Formulários controlados.
- Context API; conhecer alternativas como Zustand ou Redux Toolkit.
- React Router e hooks customizados.
- Organização de componentes, pastas e boas práticas.

### Prática
- To-do list em React.
- Dashboard consumindo a API desenvolvida na etapa 04.
- Reprodução de uma interface com componentes reutilizáveis.

### Recursos e certificações sugeridos
- Documentação oficial do React.
- freeCodeCamp — Front End Development Libraries.
- Meta Front-End Developer Professional Certificate (opcional).

---

## 07. Virtualização, armazenamento e infraestrutura física

**Objetivo:** compreender como os recursos computacionais são organizados e entregues em ambientes de datacenter.

### Virtualização e armazenamento
- Hypervisors: KVM, Proxmox, VMware vSphere/ESXi e Hyper-V.
- Máquinas virtuais, snapshots, clusters, alta disponibilidade e migração ao vivo.
- DAS, NAS, SAN, iSCSI, NFS e Fibre Channel.
- RAID, SSD/NVMe, IOPS, latência e throughput.
- Backup, regra 3-2-1, replicação e recuperação de desastres.
- Noções de HCI e Ceph.

### Infraestrutura física
- Classificação de datacenters: Tiers I a IV e TIA-942.
- Energia: UPS, geradores, PDUs e redundância N, N+1 e 2N.
- Refrigeração, CRAC/CRAH, corredores quente/frio e contenção.
- PUE e eficiência energética.
- Racks, cabeamento de cobre e fibra, identificação e organização.
- Proteção contra incêndio, controle de acesso, DCIM e capacidade.

### Prática
- Instalar Proxmox VE e criar VMs.
- Configurar storage NFS ou iSCSI.
- Testar backup e restauração.
- Desenhar um layout de sala técnica com racks, energia e refrigeração.
- Calcular carga elétrica por rack e PUE de um cenário fictício.

### Recursos e certificações sugeridos
- Documentação do Proxmox, KVM e VMware Hands-on Labs.
- Schneider Electric Data Center University.
- CDCP (EPI), se fizer sentido para a atuação profissional.
- Uptime Institute ATD ou AOS para especialização.

---

## 08. Next.js e desenvolvimento full-stack

**Objetivo:** integrar front-end, back-end e persistência em uma aplicação moderna.

### Conteúdo
- Next.js e App Router.
- Server Components e Client Components.
- Rotas, layouts, loading e error states.
- Data fetching, Server Actions e Route Handlers.
- Autenticação e autorização.
- Integração com banco de dados e APIs.
- Otimizações de imagens, fontes e metadados.
- Preparação para deploy.

### Prática
- Desenvolver uma aplicação completa, como blog com autenticação e CRUD de posts ou sistema de gestão simples.
- Documentar arquitetura, variáveis de ambiente e execução local.
- Preparar a aplicação para publicação.

### Recursos e certificações sugeridos
- Documentação oficial do Next.js.
- AWS Certified Cloud Practitioner ou Microsoft AZ-900 como fundamentos de Cloud (opcional).
- AWS Certified Developer – Associate após experiência prática com aplicações na AWS (opcional).

---

## 09. Cloud e infraestrutura como código

**Objetivo:** provisionar e configurar infraestrutura de forma reproduzível, usando um provedor de nuvem.

### Conteúdo
- IaaS, PaaS e SaaS; nuvem pública, privada e híbrida.
- Computação, armazenamento, redes, IAM e balanceamento.
- VPC, sub-redes, rotas, security groups e conectividade.
- Modelo de responsabilidade compartilhada e custos.
- Terraform para provisionamento.
- Ansible para configuração e automação.
- Git como base para versionamento da infraestrutura.
- Introdução a CI/CD.

### Prática
- Criar uma conta de laboratório em AWS, Azure ou Google Cloud.
- Provisionar uma rede e máquinas virtuais.
- Recriar a infraestrutura com Terraform.
- Configurar servidores com playbooks Ansible.
- Documentar custos, permissões e como destruir os recursos do laboratório.

### Recursos e certificações sugeridos
- AWS Skill Builder, Microsoft Learn e Google Cloud Skills Boost.
- AWS Cloud Practitioner ou AZ-900 (escolher uma certificação de fundamentos).
- HashiCorp Terraform Associate.
- AWS Solutions Architect – Associate, como evolução possível.

---

## 10. Docker, Kubernetes e GitOps

**Objetivo:** empacotar aplicações e compreender a orquestração de workloads em ambientes distribuídos.

### Conteúdo
- Docker: imagens, containers, volumes, redes e Docker Compose.
- Conceitos de orquestração.
- Kubernetes: Pods, Deployments, Services e Ingress.
- ConfigMaps, Secrets e volumes persistentes.
- Helm e gerenciamento de aplicações.
- Introdução a GitOps.

### Prática
- Containerizar a aplicação da etapa 08.
- Executar a aplicação com Docker Compose.
- Criar cluster local com kind, minikube ou k3s.
- Fazer deploy da aplicação e configurar serviços e persistência.
- Montar um cluster k3s em VMs, como laboratório de evolução.

### Recursos e certificações sugeridos
- Documentação oficial do Docker e Kubernetes.
- Linux Foundation — Introduction to Kubernetes.
- KCNA (fundamentos) e CKA (administração), conforme a necessidade.

---

## 11. CI/CD, observabilidade e SRE

**Objetivo:** automatizar entregas e operar aplicações com visibilidade, confiabilidade e capacidade de resposta a incidentes.

### Conteúdo
- Pipelines de CI/CD e automação de testes e deploy.
- GitHub Actions.
- Observabilidade: métricas, logs e traces.
- Prometheus, Grafana, Zabbix e Loki/ELK.
- SLI, SLO, SLA e error budget.
- Alertas, runbooks, gestão de incidentes e postmortems.
- ITIL: conceitos de incidentes, problemas e mudanças.
- Automação de tarefas operacionais.

### Prática
- Criar pipeline para testar e publicar a aplicação.
- Monitorar aplicação e infraestrutura com Prometheus e Grafana.
- Configurar alertas.
- Simular um incidente, registrar diagnóstico e produzir postmortem.

### Recursos e certificações sugeridos
- Livro Site Reliability Engineering e The SRE Workbook, do Google.
- Documentação do Prometheus e Grafana.
- PCA (Prometheus Certified Associate) ou CGOA (GitOps Certified Associate), se relevantes.
- ITIL 4 Foundation (opcional).

---

## 12. Segurança, continuidade e gestão

**Objetivo:** incorporar segurança, governança e recuperação desde o desenvolvimento até a operação da infraestrutura.

### Conteúdo
- Confidencialidade, integridade e disponibilidade (CIA).
- Defesa em profundidade, segmentação e Zero Trust.
- IAM, gestão de vulnerabilidades, patches e hardening.
- Segurança de aplicações, segredos e permissões.
- ISO 27001, ISO 22301 e LGPD.
- Continuidade de negócios e recuperação de desastres.
- RTO, RPO, backup e testes de restauração.
- Fornecedores, contratos, SLAs, CAPEX/OPEX e sustentabilidade.

### Prática
- Revisar permissões e exposição da aplicação e da infraestrutura.
- Escrever um plano de DR para o laboratório.
- Definir e testar objetivos de RTO/RPO.
- Fazer análise de riscos de um datacenter fictício.

### Recursos e certificações sugeridos
- Fortinet Training Institute.
- ISC2 Certified in Cybersecurity (verificar condições e disponibilidade).
- CompTIA Security+ (opcional).

---

## 13. Projeto integrador — aplicação full-stack em infraestrutura própria

**Objetivo:** demonstrar, em um único projeto documentado, a integração entre desenvolvimento e infraestrutura.

### Escopo sugerido
- Aplicação full-stack desenvolvida com Next.js, com banco de dados e autenticação.
- Código versionado no GitHub, com documentação e histórico de alterações.
- Rede de laboratório segmentada em VLANs.
- Ambiente de virtualização com Proxmox e máquinas virtuais Linux.
- Provisionamento e configuração com Terraform e Ansible, nos ambientes compatíveis.
- Aplicação empacotada em containers e publicada em Kubernetes/k3s.
- Pipeline CI/CD para testes e entrega.
- Monitoramento com Prometheus e Grafana.
- Logs, alertas, runbooks e registro de um incidente simulado.
- Documento de infraestrutura física conceitual: energia, refrigeração, racks e cabeamento.
- Plano de backup e recuperação de desastres com RTO/RPO definidos e testados.

**Entrega esperada:** repositório público com arquitetura, diagramas, instruções de reprodução, decisões técnicas, evidências dos laboratórios e aprendizados.

---

## Certificações: como priorizar

Não é necessário obter todas as certificações listadas. Priorize cursos gratuitos e laboratórios; escolha exames pagos de acordo com a direção profissional e as tecnologias que pretende utilizar.

| Momento | Opções | Foco |
|---|---|---|
| Fundamentos | freeCodeCamp, Cisco Networking Academy, Linux Foundation Introduction to Linux | Base de DEV, redes e Linux |
| Redes e sistemas | CCNA ou Network+; RHCSA ou Linux+ | Administração e conectividade |
| Datacenter | CDCP; Uptime Institute ATD/AOS | Infraestrutura física |
| Cloud e IaC | AWS Cloud Practitioner ou AZ-900; Terraform Associate | Nuvem e automação |
| Cloud native | KCNA e/ou CKA | Containers e Kubernetes |
| Operação e segurança | PCA, CGOA, Security+ ou ITIL 4 | Observabilidade, GitOps, segurança e serviços |

> Cursos gratuitos com certificado de conclusão não são necessariamente equivalentes a certificações profissionais obtidas por exame. Custos, nomes, formatos e disponibilidade mudam; confirme sempre nos sites oficiais.

## Organização sugerida do GitHub

| Prefixo | Conteúdo |
|---|---|
| `doc_` | Documentação, diagramas e roteiros |
| `git_` | Git e GitHub |
| `lnx_` | Linux e scripts |
| `net_` | Redes |
| `fe_` | Front-end |
| `be_` | Back-end e APIs |
| `fs_` | Full-stack |
| `dcn_` | Datacenter e virtualização |
| `cld_` | Cloud |
| `iac_` | Infraestrutura como código |
| `cnt_` | Containers e Kubernetes |
| `sre_` | CI/CD, observabilidade e confiabilidade |
| `sec_` | Segurança e continuidade |

Cada projeto deve ter um `README.md` com: objetivo, tecnologias, arquitetura, pré-requisitos, como executar, como testar, decisões técnicas e aprendizados.

## Checklist geral

- [ ] Etapa 01 — Fundamentos, Git, Linux e redes
- [ ] Etapa 02 — HTML e CSS
- [ ] Etapa 03 — JavaScript
- [ ] Etapa 04 — Node.js, APIs e bancos de dados
- [ ] Etapa 05 — Redes avançadas e administração Linux
- [ ] Etapa 06 — React
- [ ] Etapa 07 — Virtualização, armazenamento e datacenter
- [ ] Etapa 08 — Next.js e full-stack
- [ ] Etapa 09 — Cloud e IaC
- [ ] Etapa 10 — Docker, Kubernetes e GitOps
- [ ] Etapa 11 — CI/CD, observabilidade e SRE
- [ ] Etapa 12 — Segurança, continuidade e gestão
- [ ] Etapa 13 — Projeto integrador publicado

## Recomendações finais

- Pratique antes de buscar certificações.
- Construa projetos pequenos e evolua-os ao longo da trilha.
- Reaproveite a aplicação desenvolvida nas etapas de back-end e front-end para os laboratórios de Cloud, containers e observabilidade.
- Documente erros, soluções e decisões técnicas.
- Revise a trilha periodicamente e ajuste a profundidade conforme seus objetivos profissionais.
