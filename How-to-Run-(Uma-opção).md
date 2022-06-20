Esta página wiki apresenta uma opção de como executar o patch representado nesse trabalho.

Depois de fazer um fork ou download deste patch, siga os passos abaixo:

Passo 1. Faça um download compatível do XAMPP no link [https://www.apachefriends.org/download.html](https://www.apachefriends.org/download.html).

Passo 2. Inicie a instalação do XAMPP como administrador e selecione uma pasta fora do disco rígido, com permissão para escrita (Documentos, por exemplo).

Passo 3. Depois de concluir a instalação do XAMPP, Adicione o repositório "teste-backend" dentro da pasta xampp/htdocs

Passo 4. Execute XAMPP Control Pannel como administrador.

Passo 5. Na página inicial, na coluna intitulada "**Service**, marque as checkboxes de Apache e MySQL e confirme a instalação.

Passo 6. Feita a instalação, clique nos botões "Start" de ambas as linhas relacionadas a Apache e MySQL.

Passo 7. Quando ambos os serviços estiverem em execução, clique no botão "Admin" da linha mySQL ou acesse [http://localhost/phpmyadmin/](http://localhost/phpmyadmin/)

Passo 8. Na coluno mais à esquerda, crie um novo banco de dados com o nome (sem as aspas) "teste-backend" (_ou com o nome de sua preferência, lembrando de alterá-lo no campo correspondente no arquivo solucao/model/config.php_)

Passo 9. Para criar a tabela de inserção, selecione a aba SQL do seletor na parte superior da tela, copie, cole e execute o código abaixo (sem as aspas duplas externas):

"
SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
START TRANSACTION;
SET time_zone = "+00:00";
CREATE TABLE `transacoes` (
  `tipo` int(11) NOT NULL,
  `data_t` varchar(10) NOT NULL,
  `valor` float NOT NULL,
  `cpf` varchar(11) NOT NULL,
  `cartao` varchar(12) NOT NULL,
  `hora` varchar(8) NOT NULL,
  `dono_da_loja` varchar(14) NOT NULL,
  `nome_da_loja` varchar(19) NOT NULL,
  `id` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
ALTER TABLE `transacoes`
  ADD PRIMARY KEY (`id`);
ALTER TABLE `transacoes`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
COMMIT;
"

Passo 10. acesse (sem as aspas)"http://localhost/<<caminho>>/view/index.php" substituindo "<<caminho>>" pelo caminho criado dentro da pasta xampp/htdocs até a pasta view do projeto.


