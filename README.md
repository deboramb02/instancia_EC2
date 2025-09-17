# Projeto: Arquitetura AWS com EC2 e EBS
Este projeto apresenta um diagrama simples utilizando **Amazon Web Services (AWS)**, mostrando a relação entre instâncias **EC2**, volumes **EBS** e snapsh

## Descrição da Arquitetura
- **Cliente**: acessa a aplicação hospedada em uma instância EC2.  
- **Amazon EC2 (Elastic Compute Cloud)**: serviço de computação que permite executar instâncias (máquinas virtuais) Linux ou Windows.  
- **Amazon EBS (Elastic Block Store)**: serviço de armazenamento em blocos usado pelas instâncias EC2 para guardar dados e sistema operacional.  
- **EBS Snapshot**: cópia de segurança do volume EBS, permitindo recuperação de dados ou replicação para novas instâncias. 

## Fluxo do Diagrama
1. O **Cliente** se conecta à instância **EC2**.  
2. A instância **EC2** utiliza um **Volume EBS** para armazenamento persistente.  
3. O **Volume EBS** pode ser copiado/armazenado em um **EBS Snapshot** para backup ou restauração futura. 

## Benefícios da Arquitetura
- **Escalabilidade**: fácil aumento de capacidade das instâncias e volumes.  
- **Alta disponibilidade**: armazenamento redundante oferecido pelo EBS.  
- **Segurança**: snapshots podem ser usados para recuperação em caso de falha. 

📌 Este projeto pode ser usado como base para estudos, treinamentos ou documentação de arquiteturas em nuvem utilizando AWS.
