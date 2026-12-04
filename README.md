document.getElementById('form-imc').addEventListener('submit', function(evento) {
    // Evita que a página recarregue ao enviar o formulário
    evento.preventDefault();

    // Captura os valores dos campos
    const sexoSelecionado = document.querySelector('input[name="sexo"]:checked').value;
    const peso = parseFloat(document.getElementById('peso').value);
    const altura = parseFloat(document.getElementById('altura').value);

    // Validação simples
    if (isNaN(peso) || isNaN(altura) || peso <= 0 || altura <= 0) {
        alert('Por favor, insira valores válidos para peso e altura.');
        return;
    }

    // Cálculo do IMC
    const imc = peso / (altura * altura);
    let classificacao = '';
    let classeCor = '';

    // Lógica diferenciada por sexo
    if (sexoSelecionado === 'feminino') {
        if (imc < 19.1) {
            classificacao = 'Abaixo do peso';
            classeCor = 'alerta';
        } else if (imc <= 25.8) {
            classificacao = 'Peso normal';
            classeCor = 'normal';
        } else if (imc <= 27.3) {
            classificacao = 'Marginalmente acima do peso';
            classeCor = 'alerta';
        } else if (imc <= 32.3) {
            classificacao = 'Acima do peso ideal';
            classeCor = 'alerta';
        } else {
            classificacao = 'Obesidade';
            classeCor = 'perigo';
        }
    } else {
        // Masculino
        if (imc < 20.7) {
            classificacao = 'Abaixo do peso';
            classeCor = 'alerta';
        } else if (imc <= 26.4) {
            classificacao = 'Peso normal';
            classeCor = 'normal';
        } else if (imc <= 27.8) {
            classificacao = 'Marginalmente acima do peso';
            classeCor = 'alerta';
        } else if (imc <= 31.1) {
            classificacao = 'Acima do peso ideal';
            classeCor = 'alerta';
        } else {
            classificacao = 'Obesidade';
            classeCor = 'perigo';
        }
    }

    // Exibe o resultado na tela
    const divResultado = document.getElementById('resultado');
    document.getElementById('valor-imc').textContent = imc.toFixed(2).replace('.', ',');
    document.getElementById('classificacao-imc').textContent = classificacao;

    // Atualiza as classes de estilo para mudar a cor da caixa de resultado
    divResultado.className = 'resultado ' + classeCor;
});
# calculadora-imc-
