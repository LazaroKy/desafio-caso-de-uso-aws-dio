# Desafio de caso de uso da AWS de uma grande empresa farmacêutica 

## RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 16/08/2025 
Empresa: Abstergo Industries   
Responsável: Lázaro Kayky  

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Lázaro Kayky. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.  

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:  

Etapa 1 - Segurança e monitoramento: 
- AWS IAM  
- Gerenciar o acesso ao uso dos recursos da AWS  
- Criação de usuário para ter acesso de forma segura e limitada aos recursos da AWS  

[]()
- Security Groups
- Controlar tráfego de entrada da rede da instância EC2
- Utiliza-lo para permitir acesso da internet no ALB que acessa a instância EC2 que hospeda o backend  

[]()
- AWS CloudWatch
- Monitorar e criar alertas a partir de métricas
- Monitorar desempenho do servidor, logs e criar métricas a partir de insights para auto scaling  

[]()
- AWS VPC  
- Estabelece uma ambiente de rede virtual isolada para os recursos associados a ela em determinada região e possui subredes, que são associadas a uma zona de disponibilidade.  
- A escolha da região da VPC é muito importante, isso por estar relacionado com a experiência dos usuários. Assim, devemos criar a VPC na região mais próxima dos clientes da distribuidora para terem menor latência, além disso teremos subnets públicas onde ficará o ALB e privadas para o RDS e EC2 para garantir o isolamento. 

[]()  
Etapa 2 - Implantação: 
- AWS EC2
- Fornece ambientes virtuais, basicamente é um servidor virtual no qual possui um SO, capacidade de processamento, armazenamento..
- Hospedar aplicação back-end no qual processa os dados solicitados e enviados através da aplicação front-end. Buscando baixo custo podemos ficar 2 meses on-demand para analisar o desempenho e necessidades e então migrar para o modelo Saving plans de três anos que oferece um desconto de 72%, além do uso de AMI Ubuntu que tem um custo menor do que demais AMI. 

[]()
- AWS S3 
- Armazenar objetos, hospedar arquivos estáticos
- Utiliza-lo para hospedar a aplicação front-end na qual disponibiliza informações sobre os medicamentos que produz através da comunicação com backend e pode ser acessado pelas clientes na internet, ou seja, estará público, mas com acesso as informações só depois de se autenticar e receber a autorização de acesso. Podemos também ativar o versionamento e lifecycle para que tenhamos histórico de alterações, mas que seja apenas o entendido como aceitável para rollback e não armazenarmos versões muito antigas que ocupam espaço de armazenamento.

[]()
- AWS ALB 
- Distribuir carga entre instâncias do EC2
- Application Load balancer em subnet pública e associado a SG que libera acesso da internet para que o "frontend" o reconheça converse com o backend distribuído através dele.  

[]()
- AWS WAF 
- Atua como um firewall, talvez lembre o SG, mas é diferente, ele monitora o tráfego HTTP e protege contra ataques como XSS, injeção de SQL.
- Proteger o backend contra tráfego malicioso antes de chegar no backend. Como é aplicado ao load balancer, o cliente manda a requisição então ele verifica se está havendo algum dos ataques comuns que ele conhece e permite tráfego ou não. 
  > Como o foco é reduzir custo "poderíamos confiar" no SG e não usar o WAF, mas como a partir do WAF(olhando para arquitetura) se tem dados importantes e é preferencial ter manter os dados o mais protegidos o possível. 

[]()  
Etapa 3 - Escalibidade, Resiliência, Provisão e armazenamento: 
- AWS Auto scaling
- Escalar instâncias de acordo com a demanda para que não haja sobrecarga da máquina
- De acordo com insights de monitoramento de desempenho da instância EC2 escalar o serviço para prover mais recursos ou diminuir a quantidade de recurso provisionado. Escalar instâncias Spot ou on-demand para suprir necessidades. 

[]()
- AWS RDS
- Fornecer um banco de dados de forma relacional gerenciado
- Armazenar em tabelas os dados dos clientes, medicamentos, funcionários, distribuição, entre outros. Usar modelo saving plans para termos menor custo. 
  > Talvez poderia ser trocado por um serverless, mas aí depende do modelo que empresa usa. Isso facilitaria o uso e até diminuiria o custo por serem sob uso dos recursos e não de tempo.


## Conclusão
A implementação de ferramentas na empresa *Abstergo Industries tem como esperado escalabilidade, redução de custos, segurança e confiabilidade*, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.  

---
#### Assinatura do Responsável pelo Projeto: 
    Lázaro Kayky

