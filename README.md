# OtisFlow

**Da ocorrência à solução.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

MVP acadêmico desenvolvido para o Challenge 2026 FIAP + OTIS, voltado ao gerenciamento de ocorrências, operações e manutenção de elevadores.

[**Demonstração online**](https://otisflow-six.vercel.app/) | [**Vídeo pitch**](https://youtu.be/Qhrrqjleoms)

## Sobre o projeto

Ocorrências recebidas por diferentes canais podem gerar informações dispersas, dificultando a identificação de urgências, a organização da fila e o acompanhamento dos atendimentos.

O OtisFlow centraliza essas informações em uma plataforma que auxilia na triagem, priorização, atribuição de técnicos e análise do histórico operacional.

## Principais funcionalidades

### Dashboard

- Indicadores operacionais e gráficos dinâmicos.
- Acompanhamento de ocorrências e prioridades.
- Monitoramento de prazos e situações de risco.

### Gerenciamento de ocorrências

- Cadastro, edição e acompanhamento de chamados.
- Classificação automática baseada em regras determinísticas e explicáveis.
- Busca, filtros e ordenação por prioridade, data e prazo.
- Atribuição de técnicos e despacho em lote.
- Controle das transições de status.
- Checklist operacional e histórico de atendimento.
- Exportação CSV e relatórios de serviço em PDF por impressão.
- Relatório de passagem de turno.

### Equipamentos

- Cadastro e edição de ativos.
- Consulta ao histórico de ocorrências.
- Monitoramento da situação operacional.
- Integração entre equipamentos e chamados.

### Equipe técnica

- Cadastro e gerenciamento de profissionais.
- Sugestão de técnicos por especialidade, região, disponibilidade e carga de trabalho.
- Organização dos atendimentos atribuídos.

### Recorrências

- Identificação de padrões no histórico de ocorrências.
- Filtros por período.
- Exportação de relatórios.
- Abertura assistida de revisões preventivas.

### Gestão de SLA

- Prazos configuráveis por prioridade.
- Sinalização de vencimentos.
- Escalonamento gradual de chamados sem atribuição.
- Registro dos motivos de escalonamento.

### Experiência do usuário

- Interface responsiva para desktop e dispositivos móveis.
- Modo claro e escuro.
- Persistência das preferências e dos registros.
- Sincronização entre abas do mesmo navegador.
- Lixeira e gerenciamento de backups.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
| --- | --- |
| HTML5 | Estruturação das interfaces |
| CSS3 | Estilização, responsividade e temas |
| JavaScript | Interações, validações e regras de negócio |
| LocalStorage | Persistência local dos dados |
| BroadcastChannel | Comunicação entre abas |
| SVG | Visualização de indicadores e gráficos |
| Git e GitHub | Versionamento e colaboração |
| Vercel | Publicação da aplicação |

## Arquitetura e estrutura

```text
.
├── index.html
├── assets/
│   └── otisflow-icon.svg
├── pages/
│   ├── ocorrencias.html
│   ├── equipamentos.html
│   ├── equipe.html
│   ├── recorrencias.html
│   └── sla.html
├── css/
│   ├── base.css
│   ├── theme.css
│   ├── responsive.css
│   ├── dashboard.css
│   ├── ocorrencias.css
│   ├── equipamentos.css
│   ├── equipe.css
│   ├── recorrencias.css
│   └── sla.css
├── js/
│   ├── app.js
│   ├── classification.js
│   └── theme-init.js
└── README.md
```

Cada módulo possui sua própria estrutura HTML e CSS. Os estilos compartilhados mantêm a consistência visual da aplicação.

O arquivo `app.js` concentra o estado, a persistência e os fluxos operacionais, enquanto `classification.js` isola as regras de classificação para facilitar sua manutenção.

## Executar localmente

Não é necessário instalar dependências.

1. Clone o repositório:

```bash
git clone https://github.com/B-rya-n/OtisFlow.git
```

2. Acesse a pasta:

```bash
cd OtisFlow
```

3. Abra o arquivo `index.html` no navegador ou utilize a extensão Live Server do VS Code.

## Limitações do MVP

O OtisFlow é um projeto acadêmico demonstrativo.

- Os registros e profissionais apresentados são fictícios.
- Os dados são armazenados localmente no navegador.
- Não existe autenticação ou controle de acesso real.
- Não há integração com sistemas oficiais da OTIS.
- Os parâmetros de SLA são demonstrativos e configuráveis.
- A análise de recorrências é descritiva e não prevê falhas futuras.
- O sistema não substitui procedimentos oficiais de emergência ou avaliação profissional.

Uma evolução para ambiente multiusuário exigiria implementação de API, banco de dados e autenticação.

## Referências

- [MaintainX — Work Orders](https://help.getmaintainx.com/about-work-orders)
- [MaintainX — Assets](https://help.getmaintainx.com/about-assets)
- [MaintainX — Service Reports](https://help.getmaintainx.com/about-service-reports)
- [ServiceNow — Field Service Management](https://www.servicenow.com/products/field-service-management/what-is-fsm.html)
- [Zendesk — SLA Policies](https://support.zendesk.com/hc/en-us/articles/4408829459866-Defining-SLA-policies)

As referências foram utilizadas como inspiração funcional para o desenvolvimento do MVP.

## Equipe de desenvolvimento

- Renato Bryan Severiano Reis Oliveira
- Abner Vinicius Ferreira Botura
- [Vinicius Martins Dalpissol](https://github.com/VinasDpz)

---

Projeto acadêmico — Engenharia de Software | FIAP | Challenge OTIS 2026
