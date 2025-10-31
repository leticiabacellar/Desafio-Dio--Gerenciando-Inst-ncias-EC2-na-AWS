# ☁️ **Desafio: Gerenciamento de Instâncias EC2 na AWS**

---

## 📚 **Descrição**
Este repositório foi criado como parte do **Bootcamp Santander AWS Cloud da DIO**, com o objetivo de consolidar meus conhecimentos sobre **criação e gerenciamento de instâncias EC2** na **Amazon Web Services (AWS)**.  
Durante este desafio, pratiquei conceitos fundamentais de infraestrutura em nuvem, segurança e acesso remoto.

---

## 🎯 **Objetivos de Aprendizagem**
- ⚙️ Aplicar os conceitos de instâncias EC2 em um ambiente prático;  
- 🧾 Documentar de forma clara os processos técnicos realizados;  
- 🌐 Utilizar o GitHub para compartilhar a documentação técnica;  
- 💡 Reforçar o entendimento sobre o funcionamento do EC2 e seus componentes principais.

---

## 🧩 **Passo a Passo Realizado**

### **1️⃣ Acesso à AWS**
Acessei o console da **Amazon Web Services (AWS)** e entrei no serviço **Amazon EC2 (Elastic Compute Cloud)**.

---

### **2️⃣ Criação da Instância**
Configurei a instância com as seguintes especificações:

| Configuração | Valor |
|--------------|--------|
| **AMI (Imagem):** | Amazon Linux 2 |
| **Tipo da instância:** | `t2.micro` *(Free Tier)* |
| **Par de chaves (Key Pair):** | Criado para acesso SSH |
| **Grupo de segurança:** | Porta **22 (SSH)** e **80 (HTTP)** liberadas |

Após a configuração, cliquei em **🚀 Launch Instance** para criar a instância.

---

### **3️⃣ Conexão com a Instância**
Conectei à instância usando o **MobaXterm (Windows)** via SSH:

```bash
ssh -i "minha-chave.pem" ec2-user@<IP-PUBLICO-DA-INSTANCIA>
```


### **4️⃣ Comandos Executados**
Durante a conexão SSH, executei os seguintes comandos:
# Atualizar pacotes do sistema
sudo yum update -y


```bash
# Verificar o nome do host
hostname

# Conferir tempo de atividade da máquina
uptime

# Listar usuários conectados
who
```

### **5️⃣ Evidências e Capturas**
Durante o processo, realizei prints das etapas principais e salvei na pasta /images:


- Criação da instância
- Configuração do Security Group
- Conexão SSH
- Execução dos comandos


### **💭 Insights Aprendidos**


- ✨ A Amazon EC2 fornece máquinas virtuais escaláveis na nuvem
- 🔐 Security Groups funcionam como firewalls virtuais, controlando o tráfego
- 🪪 O uso de Key Pairs garante acesso seguro via SSH
- ⚡ A AWS permite iniciar, parar e escalar instâncias com flexibilidade
- 📦 O tipo t2.micro é ideal para testes e aprendizado dentro da camada gratuita



### **🧰 Ferramentas e Tecnologias Utilizadas**


- ☁️ Amazon Web Services (AWS)
- 💻 Amazon EC2
- 🔐 MobaXterm / Terminal SSH
- 🧠 Git e GitHub
- 📝 Markdown para documentação



### **🔗 Referências**


- 📘 Documentação Oficial AWS EC2
- 💡 DIO - Bootcamp Santander AWS Cloud
- 🧭 Guia AWS - Iniciando com EC2



### **🏁 Conclusão**

Este desafio foi uma excelente oportunidade para colocar em prática os conceitos de computação em nuvem e entender como o Amazon EC2 permite gerenciar servidores virtuais com agilidade, segurança e escalabilidade.
Documentar o processo reforçou meu aprendizado e consolidou mais um passo no meu portfólio técnico.

- 👩‍💻 Autora: Leticia Bacellar Marçal
- 📅 Bootcamp Santander AWS Cloud – DIO
  
🚀 “Aprendizado constante é o combustível da evolução.”


### **💡 Como usar no GitHub**

1. Abra seu perfil no [GitHub](https://github.com/)  
2. Crie um novo repositório com o nome: `desafio-ec2-dio`  
3. Dentro do repositório, clique em **“Add file” → “Create new file”**  
4. Nomeie o arquivo como `README.md`  
5. Cole **todo o conteúdo acima**  
6. Clique em **“Commit changes”** para salvar  

Pronto 🎉 — seu repositório vai aparecer formatado, colorido e profissional no GitHub!

