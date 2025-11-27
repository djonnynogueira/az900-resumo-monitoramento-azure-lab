# Este repositório contém o resumo das lições aprendidas sobre ferramentas de monitoramento e insights na nuvem Azure.

## Conceitos Abordados

### Fundamentos de Monitoramento na Nuvem

- **Monitoramento**: Prática de coletar, analisar e interpretar dados de sistemas em execução.
- **Alertas**: Notificações automáticas baseadas em condições predefinidas para ação rápida.
- **Métricas**: Medidas quantitativas de desempenho e saúde do sistema (CPU, memória, latência).
- **Logs**: Registros de eventos e atividades do sistema para diagnóstico e auditoria.
- **Rastreamento Distribuído**: Seguimento de requisições através de múltiplos serviços.

### Ferramentas de Monitoramento do Azure

#### Azure Monitor
- **Descrição**: Plataforma centralizada para coleta, análise e ação em dados de monitoramento.
- **Funcionalidades Principais**:
  - Coleta de métricas em tempo real
  - Armazenamento de logs e dados de diagnóstico
  - Criação de alertas e noções
  - Visualização de dados em dashboards
  - Integração com serviços externos (Slack, PagerDuty)

#### Azure Application Insights
- **Finalidade**: Monitoramento de desempenho de aplicações (APM - Application Performance Monitoring).
- **Recursos**:
  - Rastreamento de requisições e dependências
  - Detecção de anomalias e padrões
  - Análise de desempenho e latencia
  - Monitoramento de uso e comportamento de usuários
  - Testes web sintéticos

#### Azure Log Analytics
- **Propósito**: Análise avançada e consulta de logs usando KQL (Kusto Query Language).
- **Capacidades**:
  - Ingestão de dados de múltiplas fontes
  - Consultas poderosas e personalizadas
  - Criação de relatórios personalizados
  - Correlação de dados para investigação de problemas

#### Azure Service Health
- **Utilidade**: Monitoramento da saúde dos serviços Azure e impacto nos recursos.
- **Informações**:
  - Status atual dos serviços
  - Eventos planejados de manutenção
  - Avisos de saúde de recursos
  - Histórico de incidentes

#### Azure Advisor
- **Função**: Recomendações para otimizar recursos Azure.
- **Áreas de Recomendação**:
  - Confiabilidade
  - Segurança
  - Desempenho
  - Custo operacional
  - Excelencia operacional

### Melhores Práticas de Monitoramento

1. **Defina KPIs (Key Performance Indicators)**: Identifique métricas críticas para negócio.
2. **Configure Alertas Inteligentes**: Defina limiares apropriados para evitar falsos positivos.
3. **Colete Dados Suficientes**: Balance entre quantidade de dados e custo.
4. **Automatize Respostas**: Use autoscaling e runbooks para remediarção automática.
5. **Revise Regularmente**: Analise dados de monitoramento para insights contínuos.
6. **Correlacione Dados**: Combine métricas, logs e rastreamentos para visão holistica.
7. **Documente Procedimentos**: Manutenha playbooks para resposta a incidentes.

## Competências Adquiridas

- Capacidade de configurar Azure Monitor para múltiplos recursos.
- Habilidade em criar consultas KQL avançadas no Log Analytics.
- Entendimento de Application Insights para APM.
- Conhecimento de criação de alertas e notificações inteligentes.
- Habilidade em interpretar métricas e logs para diagnóstico.
- Capacidade de otimizar recursos baseado em recomendações do Advisor.
- Compreensão de monitoramento de saúde e conformidade.

## Conclusão

O monitoramento eficaz é essencial para manter aplicações e infraestrutura em bom funcionamento na nuvem. As ferramentas de monitoramento do Azure (Azure Monitor, Application Insights, Log Analytics, Service Health e Advisor) fornecem uma suite completa para visibilidade operacional, detecção proativa de problemas e otimização de recursos. Dominá-las permite que equipes de TI respondas rapidamente a incidentes, melhorem desempenho e reduzam custos operacionais.
