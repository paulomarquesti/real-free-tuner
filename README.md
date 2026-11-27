# Real Free Tuner

Afinador de instrumentos **100% gratuito, sem anúncios e sem rastreadores**, desenvolvido para rodar direto no navegador ou instalado no celular como PWA (inclusive offline).

🔗 **Acesse agora:** [paulomarquesti.github.io/real-free-tuner](https://paulomarquesti.github.io/real-free-tuner/)

## Funcionalidades

- **Modos dedicados:** Baixo 4 Cordas, Baixo 5 Cordas, Drop D, Guitarra/Violão e Cromático (Livre).
- **Motor de áudio preciso:** usa **Web Audio API** (`fftSize = 4096`) com algoritmo de **Autocorrelação** e filtro de mediana de 5 amostras para estabilizar o ponteiro e evitar saltos de oitava em notas graves.
- **Som de referência:** sintetiza a nota de cada corda com harmônico para facilitar a afinação de ouvido em alto-falantes de celular.
- **Calibração:** ajuste livre da frequência de referência (`A4 = 440 Hz` por padrão).
- **PWA Offline:** pode ser instalado direto na tela inicial do Android/iOS sem precisar de loja de aplicativos.

## Tecnologias

- HTML5, Tailwind CSS e JavaScript puro (ES6+)
- Web Audio API (`AudioContext` + `AnalyserNode`)
- PWA (`manifest.json` + Service Worker)