
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minha Página Pessoal</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            background-color: #f5f5f5;
        }
        
        .container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        h1 {
            color: #2c3e50;
            text-align: center;
            border-bottom: 3px solid #3498db;
            padding-bottom: 10px;
        }
        
        .biografia {
            background-color: #ecf0f1;
            padding: 15px;
            border-radius: 5px;
            margin: 20px 0;
        }
        
        .hobbies {
            background-color: #e8f6f3;
            padding: 15px;
            border-radius: 5px;
            margin: 20px 0;
        }
        
        .hobbies ul {
            list-style-type: none;
            padding-left: 0;
        }
        
        .hobbies li {
            background-color: #3498db;
            color: white;
            padding: 8px 15px;
            margin: 5px 0;
            border-radius: 20px;
            display: inline-block;
            margin-right: 10px;
        }
        
        .hobby-image {
            text-align: center;
            margin: 20px 0;
        }
        
        .hobby-image img {
            width: 300px;
            height: 200px;
            object-fit: cover;
            border-radius: 10px;
            border: 3px solid #3498db;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
            background-color: white;
        }
        
        th, td {
            border: 1px solid #ddd;
            padding: 12px;
            text-align: center;
        }
        
        th {
            background-color: #3498db;
            color: white;
        }
                
        .link-section {
            text-align: center;
            margin: 30px 0;
        }
        
        .link-section a {
            display: inline-block;
            background-color: #e74c3c;
            color: white;
            padding: 12px 25px;
            text-decoration: none;
            border-radius: 5px;
            transition: background-color 0.3s;
        }
        
        .link-section a:hover {
            background-color: #c0392b;
        }

	.botao-interativo {
            text-align: center;
            margin: 20px 0;
        }
        
        .botao-interativo button {
            background-color: #27ae60;
            color: white;
            padding: 12px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            transition: background-color 0.3s;
        }
        
        .botao-interativo button:hover {
            background-color: #229954;
        }
        
        .mensagem {
            margin-top: 15px;
            padding: 15px;
            background-color: #d5f4e6;
            border-left: 4px solid #27ae60;
            border-radius: 5px;
            font-style: italic;
            display: none;
    </style>


</head>
<body>
    <div class="container">
        <!-- 1. Título principal -->
        <h1>Guilherme Ferreira Antunes</h1>
        
        <!-- 2. Parágrafo com autobiografia -->
        <div class="biografia">
            <p>Olá! Meu nome é Guilherme Ferreira Antunes, tenho 19 anos e moro em Fazenda Rio Grande, PR. Sou estudante de Engenharia de Software e gosto muito da área de tecnologia. Nas horas vagas, gosto de jogar video games, conversar com meus amigos, assistir filmes e pescar.</p>
        </div>

	<!-- Botão interativo -->
        <div class="botao-interativo">
            <button onclick="mostrarMensagem()">Clique para ver uma mensagem!</button>
            <div id="mensagem" class="mensagem">
                "A partir do momento que você entende que certas coisas você não consegue controlar, sua vida fica muito 
	mais tranquila!" 
            </div>
        </div>
        
        <!-- 3. Lista não ordenada com hobbies -->
        <div class="hobbies">
            <h2>Meus Hobbies Favoritos</h2>
            <ul>
                <li>Videos Games</li>
                <li>Filmes</li>
                <li>Pescar</li>
            </ul>
        </div>
        
        <!-- 4. Imagem representando um hobby -->
        <div class="hobby-image">
            <h3>Fotografia - Uma das minhas paixões</h3>
            <img src="https://nxboats.com.br/wp-content/uploads/2024/09/tipos-de-pesca.jpg">
        </div>
        
        <!-- 5. Tabela com países que gostaria de visitar -->
        <h2>Meus Hobbys Favoritos</h2>
        <table>
            <thead>
                <tr>
                    <th>Habby</th>
                    <th>O que mais gosto nela</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Video Games</td>
                    <td>Jogar junto com meus amigos e rir bastante</td>
                </tr>
                <tr>
                    <td>Filmes</td>
                    <td>Assistir filmes com meu pais</td>
                </tr>
                <tr>
                    <td>Pescaria</td>
                    <td>Sair para pescar junto do meu pai</td>
                </tr>
            </tbody>
        </table>
        
        <!-- 6. Link para site de interesse -->
        <div class="link-section">
            <h3>Site de Interesse</h3>
            <a href="https://maxroll.gg/lost-ark" target="_blank"> Maxroll - Site de Builds de Jogo</a>
        </div>
    </div>
	<script>
        function mostrarMensagem() {
            const mensagem = document.getElementById('mensagem');
            const botao = document.querySelector('.botao-interativo button');
            
            if (mensagem.style.display === 'none' || mensagem.style.display === '') {
                mensagem.style.display = 'block';
                botao.textContent = 'Ocultar mensagem';
                botao.style.backgroundColor = '#e74c3c';
            } else {
                mensagem.style.display = 'none';
                botao.textContent = 'Clique para ver uma mensagem!';
                botao.style.backgroundColor = '#27ae60';
            }
        }
    </script>

</body>
</html>