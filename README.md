# SOC Home Lab — Wazuh SIEM

Laboratório prático de Segurança da Informação voltado ao monitoramento de endpoints Windows, coleta e análise de eventos de segurança, investigação de autenticações e desenvolvimento de regras personalizadas de detecção utilizando o Wazuh.

**Autor:** Rodrigo Nakamine Dos Santos  
**Área:** Segurança da Informação | SOC | Blue Team  
**GitHub:** [@japanaiso](https://github.com/japanaiso)

---

## 1. Sobre o projeto

O SOC Home Lab foi desenvolvido com o objetivo de colocar em prática conceitos e ferramentas utilizados em operações de segurança (Security Operations Center).

O ambiente utiliza o Wazuh como plataforma central de monitoramento, recebendo eventos de um endpoint Windows 11 por meio do Wazuh Agent.

Durante o desenvolvimento, foram realizadas atividades de integração do endpoint, coleta de eventos do Windows, análise de falhas de autenticação, criação de uma regra personalizada e investigação dos alertas gerados.

## 2. Objetivos

- Implementar uma plataforma Wazuh para monitoramento de segurança.
- Integrar um endpoint Windows por meio do Wazuh Agent.
- Coletar e analisar eventos do canal Security do Windows.
- Investigar eventos de autenticação bem-sucedida e malsucedida.
- Desenvolver e validar uma regra personalizada de detecção.
- Investigar alertas e relacioná-los aos eventos originais.

## 3. Arquitetura do laboratório

O ambiente foi construído utilizando duas máquinas:

| Componente | Tecnologia | Função |
|---|---|---|
| Servidor SIEM | Ubuntu Server 24.04 | Hospedagem do Wazuh Manager e Dashboard |
| Endpoint | Windows 11 | Sistema monitorado |
| Agente | Wazuh Agent | Coleta e encaminhamento dos eventos |

### Fluxo de monitoramento

1. O endpoint Windows registra eventos de segurança.
2. O Wazuh Agent coleta os registros configurados.
3. Os eventos são encaminhados ao Wazuh Manager.
4. O Wazuh processa os registros e aplica suas regras de detecção.
5. O Dashboard permite visualizar e investigar os eventos e alertas.

## 4. Tecnologias utilizadas

- **Wazuh 4.14.10** — Monitoramento e análise de eventos de segurança.
- **Ubuntu Server 24.04** — Sistema operacional do servidor.
- **Windows 11** — Endpoint monitorado.
- **Wazuh Agent** — Coleta e encaminhamento de eventos.
- **Windows Security Event Log** — Fonte dos registros de autenticação.

## 5. Implementações realizadas

### Monitoramento do endpoint Windows

Integração do computador Windows 11, identificado no laboratório como PC-DIGO, por meio do Wazuh Agent.

A integração permitiu acompanhar o estado do agente e centralizar os eventos coletados pelo endpoint.

### Coleta e análise de eventos

Foram analisados registros do canal Security do Windows, com destaque para:

| Event ID | Descrição |
|---|---|
| 4624 | Auditoria de logon bem-sucedido |
| 4625 | Falha na tentativa de logon |

A investigação considerou campos como usuário de destino, tipo de logon, status e substatus da autenticação.

### Regra personalizada de detecção

Foi desenvolvida a regra personalizada **100100**, com o objetivo de identificar múltiplas falhas de autenticação em uma janela temporal.

| Parâmetro | Configuração |
|---|---|
| ID da regra | 100100 |
| Regra de referência | 60122 |
| Frequência | 5 eventos |
| Janela temporal | 120 segundos |
| Nível de alerta | 10 |

A regra foi validada por meio de um teste controlado com cinco falhas de autenticação em menos de 120 segundos, resultando na geração do alerta personalizado.

### Investigação e correlação

Após a geração do alerta, foram consultados os eventos originais do Windows e os registros produzidos pela regra personalizada.

Essa etapa permitiu relacionar as falhas de autenticação identificadas pelo Event ID 4625 ao alerta 100100, analisando os detalhes disponíveis para contextualizar a atividade observada.

## 6. Evidências do laboratório

As evidências visuais demonstram as principais etapas de implementação, monitoramento e validação do laboratório.

### Endpoint monitorado

![Dashboard do Wazuh](EVIDENCIAS/01-Dashboard/01-dashboard-lista-de-agentes.png)

*Agente Windows PC-DIGO registrado e ativo no Dashboard do Wazuh.*

### Coleta de eventos Windows

![Evento Windows 4625](EVIDENCIAS/02-Eventos-Windows/02-evento-4625-falha-autenticacao.png)

*Registro de falha de autenticação do Windows, identificado pelo evento 4625.*

### Regra personalizada

![Alerta da regra personalizada 100100](EVIDENCIAS/03-Regra-Personalizada/14-alerta-regra-personalizada-100100.png)

*Alerta gerado pela regra personalizada após o teste controlado de múltiplas falhas de autenticação.*

### Investigação de eventos

![Correlação do alerta 100100](EVIDENCIAS/04-Investigacao/15A-correlacao-alerta-100100.png)

*Correlação do alerta personalizado com os registros de falha de autenticação.*

![Evento original 4625](EVIDENCIAS/04-Investigacao/15B-evento-original-4625.png)

*Detalhamento do evento original do Windows utilizado durante a investigação.*

## 7. Resultados obtidos

O desenvolvimento do laboratório permitiu:

- Implantar o Wazuh em um servidor Ubuntu.
- Integrar e monitorar um endpoint Windows 11.
- Centralizar eventos do canal Security.
- Investigar registros de autenticação.
- Compreender a classificação de eventos pelas regras nativas do Wazuh.
- Desenvolver e validar uma regra personalizada.
- Gerar e investigar um alerta de múltiplas falhas de autenticação.
- Identificar limitações e oportunidades de aprimoramento da detecção.

## 8. Limitações e melhorias futuras

A regra personalizada 100100 utiliza frequência de eventos e uma janela temporal, mas não estabelece critérios explícitos de agrupamento por usuário ou endereço IP de origem.

Como oportunidades de evolução, destacam-se:

- Aprimorar a correlação por usuário e endereço IP.
- Integrar outras fontes de logs.
- Desenvolver novas regras de detecção.
- Explorar monitoramento de integridade de arquivos (FIM).
- Integrar ferramentas de análise de tráfego, como Wireshark e Suricata.
- Ampliar os testes de detecção e investigação.

Essas funcionalidades são possibilidades futuras e não devem ser interpretadas como implementações já concluídas.

## 9. Documentação completa

A documentação técnica apresenta o desenvolvimento do laboratório, as configurações realizadas, as evidências coletadas, a validação da regra personalizada e os resultados obtidos.

- [Documentação completa em PDF](DOCUMENTACAO/Portfolio_SOC_Home_Lab.pdf)
- [Documento editável em Word](DOCUMENTACAO/Portfolio_SOC_Home_Lab.docx)

---

**Projeto desenvolvido para fins educacionais e de aprendizado prático em Segurança da Informação, com foco em monitoramento, análise de eventos e operações de SOC/Blue Team.**
