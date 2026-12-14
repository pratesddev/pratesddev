# Diego Prates

**Engenheiro eletricista em transição para desenvolvimento full-stack e infraestrutura moderna (Cloud, Kubernetes e SRE).**

Estudante de Análise e Desenvolvimento de Sistemas, com experiência em gestão de equipe de datacenter.  
Este repositório é o meu **caderno técnico**: registro o que estudo, o que quebro (bastante) e o que finalmente funciona.

Meus projetos levam a marca **ation** — domínio registrado para fins profissionais. 🙌🏻

![Ation baner](./assets/og-banner.svg)

---

## 🎯 Objetivo

Unir os dois lados da tecnologia em uma **trilha única**:

- **Construir** aplicações (lado Dev)
- **Entender** onde e como elas rodam, da sala do datacenter à nuvem (lado Infra Moderna)

Linux e Git são a base das duas frentes. Cada fase abaixo tem um tema de Dev e um de Infra, e o mesmo aplicativo evolui ao longo delas: nasce no front-end, ganha back-end, vai para uma VM, depois para a nuvem, para contêineres e, por fim, para um cluster monitorado.

---

## 🗺️ Roteiro de estudos

> ✅ Concluído · 🟡 Em andamento · ⏳ Planejado

| Fase | 🧑‍💻 Dev | 🏗️ Infra | Entrega da fase |
| --- | --- | --- | --- |
| **1. Base** | Git e GitHub ✅ | Fundamentos de TI ✅ · Linux: terminal, permissões e shell script 🟡 | Repositório organizado e scripts básicos |
| **2. Front-end e redes** | HTML e CSS 🟡 · JavaScript ⏳ | Redes: TCP/IP, sub-redes, DNS e DHCP 🟡 | Portfólio em HTML/CSS/JS + laboratório de rede |
| **3. Back-end e servidores** | Node.js, API REST e SQL ⏳ | Linux de servidor: systemd, SSH, Nginx e serviços de rede ⏳ | API publicada em um servidor Linux |
| **4. Full stack e redes avançadas** | React e Next.js ⏳ | VLANs, roteamento, leaf-spine e VXLAN ⏳ | Aplicação full stack (ex.: controle financeiro) |
| **5. Virtualização e datacenter físico** | Deploy do app em VM própria ⏳ | Proxmox/KVM, NAS/SAN, backup e DR · Tiers, energia, refrigeração, PUE, cabeamento e DCIM ⏳ | Cluster Proxmox + projeto físico do datacenter |
| **6. Cloud e IaC** | App rodando na AWS ⏳ | AWS (VPC, IAM), Terraform e Ansible ⏳ | Infraestrutura do app como código |
| **7. Contêineres e Kubernetes** | Dockerizar o app ⏳ | Docker, Compose, k3s, Helm e GitOps ⏳ | App em contêineres rodando no cluster |
| **8. CI/CD, observabilidade e SRE** | Pipeline com GitHub Actions ⏳ | Prometheus, Grafana, SLI/SLO, incidentes e postmortems ⏳ | Deploy automatizado + monitoramento e runbook |
| **9. Segurança e continuidade** | Autenticação e boas práticas web ⏳ | Zero trust, ISO 27001, LGPD, plano de continuidade, RTO/RPO ⏳ | Plano de continuidade com RTO/RPO testados |

> Roteiro detalhado do lado Dev: [`trilha-dev.md`](https://github.com/pratesddev/doc_trilha_dev).  
> Roteiro detalhado do lado Infra: [`doc_trilha_infra_moderna`](https://github.com/pratesddev/doc_trilha_infra_moderna).

### 🏁 Projeto final da trilha

Um **mini datacenter virtual** documentado no GitHub: rede segmentada em VLANs, cluster Proxmox, servidores provisionados com Terraform e Ansible, cluster k3s com uma aplicação em contêineres, monitoramento com Prometheus e Grafana, projeto físico (energia, refrigeração e racks) e plano de backup e DR com RTO e RPO testados. A aplicação é a mesma que evolui desde a fase 4.

### 📚 Cursos de referência

| Frente | Material |
| --- | --- |
| Front-end e full stack | Origamid, Curso Web Moderno (Coder), Desenvolvimento Web Completo (Udemy), Danki Code (apoio) |
| Linux e servidores | Up Linux, Administração de Servidores e Serviços de Rede (Udemy) |
| Redes | Redes de Computadores Completo e Arquitetura de Redes (Udemy), Cisco Networking Academy |
| Cloud, contêineres e DevOps | Trilhas da DIO, KodeKloud, documentação oficial (AWS, Terraform, Kubernetes) |
| Datacenter físico | Schneider Electric Data Center University |

---

## 🏅 Certificações

**Legenda:**

- 🟢 Gratuita + Recomendada
- 🟠 Gratuita + Obrigatória
- 🔵 Paga + Recomendada
- 🔴 Paga + Obrigatória

Ordenadas por **fase da trilha**. Para o lado Dev, o portfólio de projetos pesa mais que certificado pago; por isso as certificações pagas ficam concentradas em Infra.

### Gratuitas

| Fase | Certificação | Área | Tipo | Status |
| --- | -------------- | ------ | ------ | -------- |
| 1 | Linux Foundation: *Introduction to Linux* | Linux | 🟢 Gratuita + Recomendada | ⏳ Planejada |
| 2 a 4 | freeCodeCamp (Responsive Web Design, JavaScript, Front End Libraries, Back End and APIs) | Front-end / Full-stack | 🟢 Gratuita + Recomendada | ⏳ Planejada |
| 2 | Cisco Networking Academy (*Networking Basics* e *Switching, Routing and Wireless Essentials*) | Redes | 🟢 Gratuita + Recomendada | ⏳ Planejada |
| 5 | Schneider Electric Data Center University | Infraestrutura física de datacenter | 🟢 Gratuita + Recomendada | ⏳ Planejada |
| 9 | Fortinet NSE 1 a 3 | Segurança | 🟢 Gratuita + Recomendada | ⏳ Planejada |
| 6 | Microsoft Azure Fundamentals (AZ-900) | Cloud | 🟢 Gratuita + Recomendada* | ⏳ Planejada |

\* AZ-900 costuma sair gratuita via vouchers de eventos Microsoft; sem voucher, é paga (~US$ 99).

### Pagas

| Fase | Certificação | Área | Tipo | Custo estimado | Status |
| --- | -------------- | ------ | ------ | ---------------- | -------- |
| 6 | AWS Certified Solutions Architect – Associate | Cloud | 🔴 Paga + Obrigatória | US$ 150 | ⏳ Planejada |
| 6 | HashiCorp Certified: Terraform Associate | IaC | 🔴 Paga + Obrigatória | ~US$ 70,50 + impostos | ⏳ Planejada |
| 7 | CKA (Certified Kubernetes Administrator) | Kubernetes | 🔴 Paga + Obrigatória | US$ 445 (inclui 1 retake) | ⏳ Planejada |
| 7 | KCNA (Kubernetes and Cloud Native Associate), preparatória para a CKA | Cloud native | 🔵 Paga + Recomendada | ~US$ 250 | ⏳ Planejada |
| 4 | Cisco CCNA **ou** CompTIA Network+ (escolher uma) | Redes | 🔵 Paga + Recomendada | Verificar no site oficial | ⏳ Planejada |
| 3 | LFCS (Linux Foundation Certified System Administrator) **ou** Red Hat RHCSA | Linux | 🔵 Paga + Recomendada | LFCS: US$ 445 (inclui 1 retake) · RHCSA: verificar no site oficial | ⏳ Planejada |
| 5 | CDCP (Certified Data Centre Professional, EPI) | Infraestrutura física de datacenter | 🔵 Paga + Recomendada | Verificar no site oficial | ⏳ Planejada |
| 6 | AWS Certified Cloud Practitioner (opcional: só vale pelo desconto de 50% na prova seguinte) | Cloud | 🔵 Paga + Recomendada | US$ 100 | ⏳ Planejada |

### Etapa avançada (depois da CKA)

| Certificação | Área | Tipo | Custo estimado | Status |
| -------------- | ------ | ------ | ---------------- | -------- |
| PCA (Prometheus Certified Associate) | Observabilidade | 🔵 Paga + Recomendada | Verificar no site oficial | ⏳ Planejada |
| CGOA (GitOps Certified Associate) | GitOps | 🔵 Paga + Recomendada | Verificar no site oficial | ⏳ Planejada |
| CompTIA Security+ | Segurança | 🔵 Paga + Recomendada | Verificar no site oficial | ⏳ Planejada |
| CKS (Certified Kubernetes Security Specialist) | Segurança K8s | 🔵 Paga + Recomendada | US$ 445 (inclui 1 retake) | ⏳ Planejada |
| CNPA (Cloud Native Platform Engineer Associate) | Platform Engineering | 🔵 Paga + Recomendada | Verificar no site oficial | ⏳ Planejada |
| Uptime Institute ATD (projeto) ou AOS (operações) | Infraestrutura física de datacenter | 🔵 Paga + Recomendada | Verificar no site oficial | ⏳ Planejada |
| AWS DevOps Engineer – Professional ou Google Professional Cloud DevOps Engineer | Cloud DevOps / SRE | 🔵 Paga + Recomendada | US$ 300 (AWS) | ⏳ Planejada |

> **Notas sobre custos**  
> Valores em USD, sujeitos a variação cambial, impostos e vouchers.  
> freeCodeCamp é 100% gratuita.  
> Os cursos da Cisco Networking Academy, da Linux Foundation, da Schneider Electric e da Fortinet são gratuitos; o certificado de conclusão é diferente do exame de certificação.  
> Após a primeira certificação AWS, há 50% de desconto na próxima.  
> Sempre confirme o valor oficial no site do provedor.

---

## 🧪 Projetos

Cada projeto fica em uma pasta própria, com README, decisões técnicas e o que aprendi no caminho.
Nesta seção estão indicados os projetos mais relevantes da trilha.

| Projeto | O que é | Tecnologias | Status |
| --------- | --------- | ------------- | -------- |
| [Página Pessoal](https://github.com/pratesddev/fe_pagina_pessoal) | Curriculo profissional | HTML5 & CSS3 | ✅ Concluído |
| [Finans](https://github.com/pratesddev/fe_finans) | Página ficticia de uma instituição de gestão financeira | HTML5 & CSS3 | ✅ Concluído |
| [Museu Nacional](https://github.com/pratesddev/fe_museu_nacional) | Página fictícia do Museu Nacional | HTML5 & CSS3 | ✅ Concluído |
| [Bikraft](https://github.com/pratesddev/fe_bikecraft) | Projeto para uma loja de venda de bicicletas elétricas | HTML5 & CSS3 | 🟡 Em andamento |

> Ainda está começando. Os primeiros projetos aparecerão conforme a trilha avançar. 😄

---

## 📂 Organização do repositório

| Prefixo | Conteúdo |
| --------- | ---------- |
| `doc` | Documentação |
| `git` | Git e GitHub |
| `lnx` | Linux |
| `fe` | Front-end |
| `be` | Back-end |
| `fs` | Full-stack |
| `cld` | Cloud |
| `cnt` | Containers e Kubernetes |
| `iac` | Infraestrutura como código |
| `sre` | Observabilidade e confiabilidade |

**Exemplos:** `git_comandos_iniciais`, `lnx_scripts`, `fe_html_css_portfolio`, `iac_terraform_primeiro_modulo`

---

## 🧰 Setup

- **Sistema:** Linux (Ubuntu)
- **Editor:** VS Code
- **Versionamento:** Git + GitHub

---

## 🛠️ Tecnologias

### Em uso

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

### Em estudo

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)

---

## 📫 Contato

- LinkedIn: [linkedin.com/in/prates-diego](https://linkedin.com/in/prates-diego)
- E-mail: [dmoprates1@gmail.com](mailto:dmoprates1@gmail.com)

---

⭐ Se este repositório te ajudou ou inspirou de alguma forma, deixe uma estrela. Isso me motiva a continuar documentando a jornada.
