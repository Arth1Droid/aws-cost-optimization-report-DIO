# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 12/12/2025  
**Empresa:** Abstergo Industries  
**Responsável:** Arthur Barros  

---

## 📘 Introdução
Este relatório apresenta o processo de implementação de ferramentas em nuvem na empresa **Abstergo Industries**, realizado por **Arthur Barros**.  
O objetivo principal foi selecionar e aplicar **três serviços AWS** capazes de reduzir custos operacionais imediatos, otimizando infraestrutura, armazenamento de dados e processos internos da empresa farmacêutica.

---

## ⚙️ Descrição do Projeto
O projeto de otimização utilizou três ferramentas AWS, cada uma escolhida para atacar pontos específicos de desperdício: **armazenamento**, **servidores ociosos** e **monitoramento de custos**.

---

##  Etapa 1 – Amazon S3 (Armazenamento Inteligente em Nuvem)

### **📌 Nome da ferramenta:**  
**Amazon Simple Storage Service (S3)**

### **🎯 Foco da ferramenta:**  
Armazenamento escalável e de baixo custo

### ** Caso de uso:**  
A empresa armazenava grandes volumes de arquivos médicos, relatórios laboratoriais e documentos regulatórios em servidores locais de alto custo.  
O **Amazon S3** foi configurado com **S3 Intelligent-Tiering**, movendo automaticamente arquivos pouco acessados para classes de armazenamento mais baratas.  

Essa implementação resultou em:  
- Redução significativa dos gastos com backup  
- Eliminação da manutenção de hardware físico  
- Otimização do acesso aos dados

---

## Etapa 2 – Amazon EC2 com Instâncias Reservadas

### **📌 Nome da ferramenta:**  
**Amazon Elastic Compute Cloud (EC2)**

### **🎯 Foco da ferramenta:**  
Redução de custos de infraestrutura computacional

### **📝 Caso de uso:**  
Os sistemas internos da farmacêutica rodavam em servidores 24/7, mesmo com baixa utilização em vários períodos.  
Ao migrar para o EC2 usando **Instâncias Reservadas (RI)** — que oferecem descontos de até **72%** — foi possível manter os mesmos sistemas funcionando com menor custo.

Além disso:  
- Workloads temporais foram movidos para **Instâncias Spot**, que são ainda mais econômicas  
- O uso da infraestrutura tornou-se mais flexível e escalável

---

## Etapa 3 – AWS Cost Explorer + AWS Budgets

### **📌 Nome da ferramenta:**  
**AWS Cost Explorer** / **AWS Budgets**

### **🎯 Foco da ferramenta:**  
Monitoramento e previsão de gastos em tempo real

### **📝 Caso de uso:**  
Para evitar surpresas financeiras no fim do mês, foram configurados dashboards e alertas personalizados.  

O **Cost Explorer** permitiu:  
- Analisar quais setores consumiam mais recursos  
- Tomar decisões sobre redimensionamento de EC2 e S3  

O **AWS Budgets** permitiu:  
- Criar alertas de uso com base em um limite de orçamento  
- Envio automático de notificações por e-mail

---

## Conclusão
A implementação dessas ferramentas na **Abstergo Industries** proporcionou:

- 💰 Redução de custos operacionais imediatos  
- ☁️ Armazenamento mais seguro, escalável e barato  
- ⚡ Uso mais eficiente da infraestrutura computacional  
- 📊 Maior transparência e controle sobre gastos mensais  

Com isso, a empresa ganhou eficiência e previsibilidade financeira.  
Recomenda-se continuar monitorando o ambiente e expandir o uso de serviços gerenciados AWS para ampliar os benefícios.

---

## Assinatura do Responsável pelo Projeto  
**Arthur Barbosa Barros**
