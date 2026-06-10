<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Projeto Agrinho 2026 - Sustentabilidade no Campo</title>
    <link rel="stylesheet" href="style.css">
</head>
<body> 
  <header>
        <h1>Agrinho 2026</h1>
        <p>Agro forte, futuro sustentável: equilíbrio entre produção e meio ambiente</p>
    </header>
    <main class="container">
        <section class="card-calculadora">
            <h2>Calculadora de Impacto Ecológico</h2>
            <p>Descubra o quanto sua propriedade pode economizar adotando práticas sustentáveis!</p>
            
            <form id="agrinhoForm">
                <div class="campo">
                    <label for="hectares">Tamanho da propriedade (em Hectares):</label>
                    <input type="number" id="hectares" min="1" placeholder="Ex: 50" required>
                </div>
                <div class="campo">
                    <label for="tecnologia">Prática sustentável adotada:</label>
                    <select id="tecnologia" required>
                        <option value="gotejamento">Irrigação por Gotejamento (Economia de Água)</option>
                        <option value="solar">Energia Solar Fotovoltaica (Energia Limpa)</option>
                        <option value="organico">Uso de Bioinsumos (Redução de Químicos)</option>
                    </select>ocument.getElementById('agrinhoForm').addEventListener('submit', function(event) {
    // Impede a página de recarregar ao enviar o formulário
    event.preventDefault();

    // Captura os valores digitados pelo usuário
    const hectares = parseFloat(document.getElementById('hectares').value);
    const tecnologia = document.getElementById('tecnologia').value;
    
    // Variáveis para guardar a mensagem gerada
    let mensagem = "";

    // Lógica matemática fictícia baseada em dados reais de preservação
    if (tecnologia === "gotejamento") {
        const aguaEconomizada = hectares * 15000; // litros aproximados por safra
        mensagem = `Adotando o Gotejamento em sua propriedade de ${hectares} hectares, estima-se uma economia de até <strong>${aguaEconomizada.toLocaleString()} litros de água</strong> por safra, otimizando o uso do recurso natural.`;
    } else if (tecnologia === "solar") {
        const co2Evitado = hectares * 250; // kg de CO2 evitados
        mensagem = `A transição para Energia Solar em uma área equivalente a ${hectares} hectares reduz a emissão de aproximadamente <strong>${co2Evitado.toLocaleString()} kg de CO2</strong> na atmosfera por ano!`;
    } else if (tecnologia === "organico") {
        const quimicosEvitados = hectares * 12; // kg de defensivos a menos
        mensagem = `Ao utilizar Bioinsumos, sua produção em ${hectares} hectares deixa de aplicar cerca de <strong>${quimicosEvitados.toLocaleString()} kg de químicos sintéticos</strong>, enriquecendo a biologia nativa do solo.`;
    }

    // Exibe o resultado na tela tirando a classe 'hidden' do CSS
    document.getElementById('textoResultado').innerHTML = mensagem;
    document.getElementById('resultado').classList.remove('hidden');
});

// Reseta o simulador
document.getElementById('btnLimpar').addEventListener('click', function() {
    document.getElementById('agrinhoForm').reset();
    document.getElementById('resultado').classList.add('hidden');
});
                </div>
                <button type="submit">Calcular Impacto</button>
            </form>
        </section>

        <section id="resultado" class="card-resultado hidden">
            <h3>Resultado da Simulação</h3>
            <p id="textoResultado"></p>
            <button id="btnLimpar">Nova Simulação</button>
        </section>
    </main>

    <footer>
        <p>Saber e Atuar para Melhorar o Mundo - Projeto Escolar Agrinho</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: #f4f9f4;
    color: #2c3e50;
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

/* Cabeçalho */
header {
    background-color: #2e7d32;
    color: white;
    text-align: center;
    padding: 2rem 1rem;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

header h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
}

/* Conteúdo Principal */
.container {
    flex: 1;
    max-width: 600px;
    width: 90%;
    margin: 2rem auto;
}

.card-calculadora, .card-resultado {
    background: white;
    padding: 2rem;
    border-radius: 12px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
    border-top: 5px solid #4caf50;
    margin-bottom: 2rem;
}

h2, h3 {
    color: #1b5e20;
    margin-bottom: 1rem;
}

/* Formulários */
.campo {
    margin-bottom: 1.5rem;
}

label {
    display: block;
    margin-bottom: 0.5rem;
    font-weight: bold;
}

input, select {
    width: 100%;
    padding: 0.8rem;
    border: 2px solid #c8e6c9;
    border-radius: 6px;
    font-size: 1rem;
    outline: none;
    transition: border-color 0.3s;
}

input:focus, select:focus {
    border-color: #4caf50;
}
/* Botões */
button {
    background-color: #4caf50;
    color: white;
    border: none;
    padding: 1rem 2rem;
    font-size: 1rem;
    font-weight: bold;
    border-radius: 6px;
    cursor: pointer;
    width: 100%;
    transition: background 0.3s;
}

button:hover {
    background-color: #388e3c;
}

#btnLimpar {
    background-color: #757575;
    margin-top: 1rem;
}

#btnLimpar:hover {
    background-color: #616161;
}

/* Lógica de exibição */
.hidden {
    display: none;
}

/* Rodapé */
footer {
    background-color: #1b5e20;
    color: #e8f5e9;
    text-align: center;
    padding: 1rem;
    font-size: 0.9rem;
}
ocument.getElementById('agrinhoForm').addEventListener('submit', function(event) {
    // Impede a página de recarregar ao enviar o formulário
    event.preventDefault();

    // Captura os valores digitados pelo usuário
    const hectares = parseFloat(document.getElementById('hectares').value);
    const tecnologia = document.getElementById('tecnologia').value;
    
    // Variáveis para guardar a mensagem gerada
    let mensagem = "";

    // Lógica matemática fictícia baseada em dados reais de preservação
    if (tecnologia === "gotejamento") {
        const aguaEconomizada = hectares * 15000; // litros aproximados por safra
        mensagem = `Adotando o Gotejamento em sua propriedade de ${hectares} hectares, estima-se uma economia de até <strong>${aguaEconomizada.toLocaleString()} litros de água</strong> por safra, otimizando o uso do recurso natural.`;
    } else if (tecnologia === "solar") {
        const co2Evitado = hectares * 250; // kg de CO2 evitados
        mensagem = `A transição para Energia Solar em uma área equivalente a ${hectares} hectares reduz a emissão de aproximadamente <strong>${co2Evitado.toLocaleString()} kg de CO2</strong> na atmosfera por ano!`;
    } else if (tecnologia === "organico") {
        const quimicosEvitados = hectares * 12; // kg de defensivos a menos
        mensagem = `Ao utilizar Bioinsumos, sua produção em ${hectares} hectares deixa de aplicar cerca de <strong>${quimicosEvitados.toLocaleString()} kg de químicos sintéticos</strong>, enriquecendo a biologia nativa do solo.`;
    }

    // Exibe o resultado na tela tirando a classe 'hidden' do CSS
    document.getElementById('textoResultado').innerHTML = mensagem;
    document.getElementById('resultado').classList.remove('hidden');
});

// Reseta o simulador
document.getElementById('btnLimpar').addEventListener('click', function() {
    document.getElementById('agrinhoForm').reset();
    document.getElementById('resultado').classList.add('hidden');
});
