# Sobrinhos.com, portal de vagas

Portal de vagas de emprego que eu pensei e criei do zero em PHP e MySQL, como **projeto pessoal**. Ele reúne vagas de emprego, estágio e nível superior, permite que empresas anunciem vagas, tem notícias e uma área do usuário com login.

> O projeto está **pausado**. O código fica aqui como registro do que construí.

![Painel do usuário](docs/painel.png)

## Funcionalidades

**Vagas**
- Listagem de vagas por tipo: emprego, estágio e nível superior.
- Vagas recentes na página inicial e busca de vagas.
- Página para empresas anunciarem uma vaga, com tela de confirmação.

**Conteúdo**
- Notícias, com notícia em destaque e formulário para publicar.
- Página de currículo, além das páginas Sobre e Contato.

**Conta do usuário**
- Cadastro e login com a senha guardada como hash (`password_hash` e `password_verify`).
- Consultas com *prepared statements* no login e na troca de senha.
- Esqueci minha senha: o sistema gera um token, envia o link de redefinição por e-mail com **PHPMailer** e apaga o token depois do uso.
- Painel do usuário com resumo, configurações da conta e troca de senha.

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Back-end | PHP, MySQL (mysqli), Composer |
| E-mail | PHPMailer |
| Front-end | HTML, CSS, JavaScript, jQuery, Bootstrap |

## Estrutura

```
index.php, recentes.php     página inicial e vagas recentes
vagas/                      emprego, estágio e nível superior
anunciar/                   anúncio de vaga pelas empresas
noticias/                   notícias e formulário de notícia
login/                      login, cadastro, esqueci a senha e redefinição
painelUser/                 painel do usuário, configurações e troca de senha
paginas/                    sobre, contato e pesquisa
_layout/                    cabeçalho, rodapé e arquivos do tema
vendor/                     dependências do Composer (PHPMailer)
```

## Como rodar

A pasta `_config/`, com a conexão ao banco e os dados de envio de e-mail, **não está no repositório**. Para rodar localmente:

1. Tenha PHP 7.4 ou mais novo e MySQL.
2. Crie `_config/config.php` e `_config/conx.php` com a conexão mysqli (`$conn`) e `_config/data.php` com a URL do site (`$linkSite`).
3. Crie a tabela de usuários (`tb_usuario`) e configure o SMTP do PHPMailer para o envio de e-mails.
4. Sirva a pasta com Apache ou com `php -S localhost:8000`.

## O que eu faria a seguir

- Passar todas as consultas para *prepared statements*. A redefinição de senha por token ainda monta a consulta direto com o valor recebido.
- Trocar os números de exemplo do painel do usuário por dados do banco.
- Unificar as versões do Bootstrap carregadas no layout.

Projeto de 2023. Está também no meu portfólio: [devfernandes.com.br](https://devfernandes.com.br/#projetos).
