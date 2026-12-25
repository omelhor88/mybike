# MyBike

Plataforma web de ciclismo indoor para a bicicleta YPOO X3 BC710, usando Bluetooth Low Energy e FTMS.

## Estado atual
Protótipo: painel de treino, ligação FTMS, velocidade média calculada localmente, vídeos MP4 locais e do YouTube, percurso POV sincronizado com a pedalada, importação de ficheiros GPX/XML para perfil de altitude e inclinação, sessões locais e exportação CSV.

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
- O percurso integra a velocidade recebida por Bluetooth para avançar pela estrada. Quando é importado um GPX, a distância e a inclinação apresentada são calculadas com base nos pontos e altitudes do ficheiro; sem GPX é usado um perfil demonstrativo.
- Nas subidas, o MyBike apresenta uma sugestão para aumentar manualmente a resistência; nas descidas, sugere aliviar.
- A velocidade média é estimada a partir das leituras de velocidade recebidas durante uma sessão ativa; inicia a sessão antes de pedalar para calcular a média.
- A velocidade média integra as leituras sucessivas (método trapezoidal); intervalos de notificações superiores a 5 segundos são ignorados para evitar estimativas erradas após suspensões do separador.
- Links YouTube guardados e sessões ficam no armazenamento local do browser, não na nuvem.
- Alguns vídeos YouTube não permitem reprodução incorporada; nesses casos será necessário escolher outro vídeo.
- O leitor YouTube usa a IFrame Player API. A velocidade automática usa a opção suportada mais próxima disponibilizada por cada vídeo; certos vídeos só permitem 1×. Os vídeos locais podem usar velocidades intermédias contínuas.
- A referência de 1× pode ser ajustada no separador Vídeo. Com o valor inicial de 20 km/h, por exemplo, 10 km/h pede aproximadamente 0,5× e 30 km/h pede aproximadamente 1,5×, limitado às velocidades suportadas pelo YouTube.
- O modo Jogo usa um vídeo POV escolhido pelo utilizador como cenário realista, em vez de gerar uma paisagem 3D. Aceita MP4 local e YouTube. O GPX é opcional e permite usar a distância e o perfil real de altitude do percurso para apresentar subidas e descidas.
- O botão próprio de ecrã inteiro maximiza o contentor inteiro do vídeo para manter as métricas MyBike visíveis sobre o vídeo.


## Limitações conhecidas
- As funcionalidades declaradas em `Fitness Machine Feature` não garantem que cada campo seja enviado em todos os pacotes `Indoor Bike Data`.
- Distância, cadência, potência, frequência cardíaca e calorias só aparecem quando o pacote FTMS correspondente os contém.
- O modo Jogo não gera um mundo 3D: utiliza vídeo POV incorporado para dar uma perspetiva realista de estrada; é necessário selecionar um vídeo adequado no separador Vídeo.
- Os ficheiros MP4 são lidos localmente pelo navegador e não são enviados para o site; é necessário voltar a selecioná-los noutro dispositivo ou depois de fechar o navegador. Links YouTube podem ser guardados no armazenamento local do browser e abertos noutros momentos nesse mesmo dispositivo.
- O modo Jogo também aceita MP4 local, com controlo contínuo da velocidade de reprodução. No YouTube, o controlo depende das velocidades que cada vídeo disponibiliza.
- A importação GPX lê coordenadas, altitude e extensões de velocidade, cadência e frequência cardíaca; a inclinação do HUD é calculada a partir da altitude. O XML complementar é opcional e permite ler metadados como título e framerate.
- Ainda não existe integração com Google Drive.

## Próximos passos
1. Validar pacotes reais recebidos da BC710 e conferir a descodificação FTMS.
2. Melhorar gestão de sessões, pausas e fallback de distância estimada.
3. Adicionar PWA e sincronização opcional com Supabase.
4. Evoluir o modo de jogo com mais cenários, percursos e desafios.
