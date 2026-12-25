# MyBike

Plataforma web de ciclismo indoor para a bicicleta YPOO X3 BC710, usando Bluetooth Low Energy e FTMS.

## Estado atual
Protótipo: painel de treino, ligação FTMS, velocidade média calculada localmente, vídeos locais e do YouTube com métricas sobrepostas, percurso virtual em primeira pessoa com velocidade controlada pela pedalada, avisos de subidas e descidas, sessões locais e exportação CSV.

## Tecnologias
- HTML, CSS e JavaScript sem dependências externas.
- Web Bluetooth API.
- FTMS Fitness Machine Service `0x1826` e Indoor Bike Data `0x2AD2`.
- Armazenamento local do navegador.

## Executar e publicar
1. Publicar o repositório no Vercel como projeto estático.
2. Não é necessário comando de build nem dependências.
3. Abrir o URL HTTPS num browser compatível com Web Bluetooth, por exemplo Chrome no Android ou Chrome/Edge no computador.
4. Carregar em **Ligar bicicleta** e selecionar a YPOO X3.

## Utilização
- Fechar a YPOOFIT e o nRF Connect antes de ligar o MyBike: a bicicleta pode permitir apenas uma ligação BLE central de cada vez.
- Ativar Bluetooth e conceder a permissão quando solicitada.
- Os dados não transmitidos pela bicicleta são mostrados como indisponíveis.
- O nível de resistência FTMS foi retirado da interface e das exportações porque a BC710 reportava um valor fixo. A resistência física continua a ser ajustada manualmente na bicicleta.
- O percurso virtual integra a velocidade recebida por Bluetooth para avançar pela estrada. A inclinação e as secções de montanha são simuladas pelo jogo, não medidas pela bicicleta.
- Nas subidas, o MyBike apresenta uma sugestão para aumentar manualmente a resistência; nas descidas, sugere aliviar.
- A velocidade média é estimada a partir das leituras de velocidade recebidas durante uma sessão ativa; inicia a sessão antes de pedalar para calcular a média.
- A velocidade média integra as leituras sucessivas (método trapezoidal); intervalos de notificações superiores a 5 segundos são ignorados para evitar estimativas erradas após suspensões do separador.
- Links YouTube guardados e sessões ficam no armazenamento local do browser, não na nuvem.
- Alguns vídeos YouTube não permitem reprodução incorporada; nesses casos será necessário abri-los diretamente no YouTube.
- O botão próprio de ecrã inteiro maximiza o contentor inteiro do vídeo para manter as métricas MyBike visíveis sobre o vídeo.


## Limitações conhecidas
- As funcionalidades declaradas em `Fitness Machine Feature` não garantem que cada campo seja enviado em todos os pacotes `Indoor Bike Data`.
- Distância, cadência, potência, frequência cardíaca e calorias só aparecem quando o pacote FTMS correspondente os contém.
- O jogo é um cenário 2D desenhado em Canvas com perspetiva de primeira pessoa e guiador visível; ainda não é um simulador 3D.
- A seleção de vídeo aceita ficheiros locais e links do YouTube guardados no navegador; não inclui catálogo próprio nem pesquisa automática de vídeos.

## Próximos passos
1. Validar pacotes reais recebidos da BC710 e conferir a descodificação FTMS.
2. Melhorar gestão de sessões, pausas e fallback de distância estimada.
3. Adicionar PWA e sincronização opcional com Supabase.
4. Evoluir o modo de jogo com mais cenários, percursos e desafios.
