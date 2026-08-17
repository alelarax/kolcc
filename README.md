<nav class="barra-acessibilidade" aria-label="Menu de Acessibilidade">
  <ul class="lista-acessibilidade">
    <li><button id="aumentar-fonte" class="botao-controle" aria-label="Aumentar tamanho do texto">A+</button></li>
    <li><button id="diminuir-fonte" class="botao-controle" aria-label="Diminuir tamanho do texto">A-</button></li>
    <li><button id="ler-texto" class="botao-controle" aria-label="Ler conteúdo da página em voz alta">🔊 Ouvir</button></li>
  </ul>
</nav>
/* Barra de Acessibilidade Fixa */
.barra-acessibilidade {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background-color: #1a1a1a;
  padding: 8px 16px;
  z-index: 1000;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
}

.lista-acessibilidade {
  display: flex;
  gap: 10px;
  list-style: none;
  margin: 0;
  padding: 0;
  justify-content: flex-end;
}

.botao-controle {
  background-color: #ffffff;
  color: #1a1a1a;
  border: 1px solid #cccccc;
  padding: 6px 12px;
  font-weight: bold;
  font-size: 14px;
  cursor: pointer;
  border-radius: 4px;
  transition: background-color 0.2s, color 0.2s;
}

.botao-controle:hover,
.botao-controle:focus {
  background-color: #0056b3;
  color: #ffffff;
  outline: 2px solid #ffffff;
}

/* Compensação no topo para o menu não cobrir o conteúdo */
body {
  padding-top: 50px;
  transition: font-size 0.2s ease;
}

/* Responsividade para telas menores */
@media (max-width: 600px) {
  .lista-acessibilidade {
    justify-content: center;
  }

  body {
  // Controle do Tamanho da Fonte
let tamanhoFonteAtual = 100; // Porcentagem inicial

document.getElementById('aumentar-fonte').addEventListener('click', () => {
  if (tamanhoFonteAtual < 150) { // Limite máximo de 150%
    tamanhoFonteAtual += 10;
    document.body.style.fontSize = `${tamanhoFonteAtual}%`;
  }
});

document.getElementById('diminuir-fonte').addEventListener('click', () => {
  if (tamanhoFonteAtual > 80) { // Limite mínimo de 80%
    tamanhoFonteAtual -= 10;
    document.body.style.fontSize = `${tamanhoFonteAtual}%`;
  }
});

// Leitura em Voz Alta (Web Speech API)
document.getElementById('ler-texto').addEventListener('click', () => {
  // Cancela qualquer leitura em andamento
  window.speechSynthesis.cancel();

  // Captura o texto visível da página
  const textoParaLer = document.body.innerText;

  if ('speechSynthesis' in window) {
    const mensagem = new SpeechSynthesisUtterance(textoParaLer);
    mensagem.lang = 'pt-BR'; // Define o idioma para Português do Brasil
    window.speechSynthesis.speak(mensagem);
  } else {
    alert('Seu navegador não suporta o recurso de leitura em voz alta.');
  }
});
    padding-top: 60px;
  }
}
