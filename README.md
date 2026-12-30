# TCC — Plataforma Web de Vídeos

Projeto de Trabalho de Conclusão de Curso (TCC) do curso técnico de Análise e Desenvolvimento de Sistemas (ADS) do Senai.

Aplicação web para upload e exibição de vídeos, com autenticação de usuários e área administrativa.

## Funcionalidades

- Cadastro e login de usuários, com senhas armazenadas com hash
- Recuperação de senha por e-mail, com token temporário
- Upload de vídeos (mp4, webm, ogg, mov, avi e mkv)
- Área do cliente e área do administrador, protegida por sessão
- Comunicação em tempo real com Socket.IO
- Envio de e-mails pelo servidor (SMTP)

## Tecnologias

- **Python** com **Flask** e **Flask-SocketIO** no back-end
- **MySQL** como banco de dados
- **HTML, CSS e JavaScript** no front-end
- **python-dotenv** para variáveis de ambiente

## Como rodar localmente

1. Clone o repositório:

   ```bash
   git clone https://github.com/IcaroAlvesArruda/TCC.git
   cd TCC
   ```

2. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

3. Crie um arquivo `.env` a partir do `.env.example` e preencha com suas credenciais locais (banco de dados e e-mail). Nunca envie o `.env` para o GitHub.

4. Crie o banco de dados MySQL e a tabela `usuarios`.

5. Execute a aplicação:

   ```bash
   python app.py
   ```

## Autor

Icaro Alves Arruda — estudante de ADS na Fatec Botucatu.
