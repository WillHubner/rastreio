# 📍 Rastreador de Distância — ADS

Site para medir distância em linha reta via GPS, desenvolvido para o curso de **Análise e Desenvolvimento de Sistemas**.

## Como funciona

1. Abre o site no celular
2. Digite o nome da sua equipe
3. Clique em **Iniciar** — o ponto de origem é definido automaticamente pela sua localização GPS
4. Caminhe — o mapa mostra em tempo real a linha reta e a distância
5. Clique em **Parar e Compartilhar** para gerar um print e compartilhar o resultado

## Deploy na Vercel

### Opção 1 — Via GitHub (recomendado)
1. Crie um repositório no GitHub e envie os arquivos (`index.html` + `vercel.json`)
2. Acesse [vercel.com](https://vercel.com) e clique em **New Project**
3. Importe o repositório
4. Clique em **Deploy** — pronto!

### Opção 2 — Via Vercel CLI
```bash
npm i -g vercel
cd distancia-ads
vercel --prod
```

### Opção 3 — Drag & Drop
1. Acesse [vercel.com/new](https://vercel.com/new)
2. Arraste a pasta `distancia-ads` para a área de upload

## Tecnologias
- HTML/CSS/JS puro (sem framework)
- Leaflet.js — mapa interativo (tema escuro CartoDB)
- html2canvas — captura de tela para compartilhamento
- Web Share API — compartilhamento nativo no celular
- Geolocation API — GPS em tempo real

## Arquivos
```
distancia-ads/
├── index.html    # Aplicação completa
└── vercel.json   # Configuração Vercel
```
