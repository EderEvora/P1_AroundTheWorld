# P1: Around the World (AR com Unity e Vuforia)
Autor: Éder Évora · Universidade do Mindelo · 27/11/2026

## 1. Introdução e como usar
Este projeto é uma aplicação de realidade aumentada para telemóvel Android, feita em Unity com Vuforia. A aplicação transforma cubos de papel em "souvenirs" virtuais: ao mostrar o cubo à câmara, aparecem por cima dele modelos 3D de uma atração real, com som, luz, o nome do local, a meteorologia atual e a hora local.

- **Cubo 1 (Merge Cube):** Fortim d'El Rei, Mindelo. Tempo em °F, hora em 12h (am/pm).
- **Cubo 2 (Class Cube):** Monte Verde, São Vicente. Tempo em °C, hora em 24h.

**Como usar**
1. Instalar o APK no telemóvel Android (pode aparecer um aviso do Play Protect; escolher "Instalar mesmo assim") e permitir o acesso à câmara.
2. Mostrar o cubo à câmara, a 25 a 30 cm, com boa luz e sem reflexos.
3. Rodar o cubo para ver as quatro faces: nome da atração, meteorologia, hora local e uma curiosidade.
4. Virar o cubo de cabeça para baixo: a luz muda de branca para laranja. Ao desvirar, volta ao normal.

![Cubo 1](img/merge_hora.jpg)
*Legenda: Leitura do MergeCube no Android*

![Cubo 2](img/cubo2.jpg)
*Legenda: Atualizando...*

### Limitações conhecidas
[Preencher conforme o teste final no telemóvel. Exemplo:] O Class Cube foi configurado no portal do Vuforia (alvo Multi, estado Active) e carrega sem erros no Unity, mas nos meus testes o reconhecimento foi menos fiável do que o do Merge Cube. Os padrões do Class Cube são mais finos, e creio que a qualidade da impressão e da câmara influenciam o resultado.

## 2. Código e instruções de build
- Repositório: https://github.com/EderEvora/P1_AroundTheWorld
- Versões: Unity 2021.3.6f1, Vuforia Engine 10.9.3, glTFast [versão, ver em Window → Package Manager], Android (Minimum API Level 26, IL2CPP, ARM64)
- Passos:
  1. Clonar o repositório.
  2. Descarregar o Vuforia Engine 10.9.3 (.tgz) em developer.vuforia.com → Downloads e colocá-lo em `Packages/` com o Unity fechado (não está no repositório por ter mais de 100 MB).
  3. Abrir o projeto no Unity 2021.3.6f1.
  4. Criar uma License Key no portal Vuforia (My Account → Plan & Licenses) e colá-la em Window → Vuforia Configuration → App License Key.
  5. Criar uma chave no OpenWeather e colá-la no campo `APPID=` dos scripts `WeatherAPIScript` e `WeatherAPIScript2`. O endereço tem de começar por `https://`.
  6. Instalar o pacote glTFast (Window → Package Manager → Add package by name: `com.unity.cloud.gltfast`).
  7. File → Build Settings → Android → Switch Platform. Deixar só a `P1Scene` na lista de cenas.
  8. Em Player Settings → Other Settings: Minimum API Level 26 ou superior, Scripting Backend IL2CPP, Target Architectures ARM64, Internet Access Require.
  9. Ligar o telemóvel com Depuração USB ativa e carregar em Build And Run.

## 3. Modelos e sons de terceiros
| # | Nome | Autor | Licença | Link |
|---|------|-------|---------|------|
| 1 | Palm tree | The_Structure_World (https://sketchfab.com/The_Structure_World) | CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/) | https://sketchfab.com/3d-models/young-palm-2517eb623aea48c4b4cc5e96e1e3f971 |
| 2 | Fishing boat | CharlieCatling (https://sketchfab.com/charliecatling) | SKETCHFAB Standard (https://sketchfab.com/licenses) | https://sketchfab.com/3d-models/fishing-boat-a3f138089e164200b34bfb1bebb978c2 |
| 3 | Pirate flag | SusanKing (https://sketchfab.com/krolzuzannapl) | CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/) | https://sketchfab.com/3d-models/pirate-flag-animated-e6b2c8a5be864ad6afba3bdfdde1aff2 |
| 4 | Mountain | dario scaramuzza (https://sketchfab.com/dariotolkien) | CC-BY-NC-ND-4.0 (http://creativecommons.org/licenses/by-nc-nd/4.0/) | https://sketchfab.com/3d-models/mountain-d7829c144aee4b6fa09e66e9d1891913 |
| 5 | Cloud | Daniel Cork (https://sketchfab.com/cerberus01) | CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/) | https://sketchfab.com/3d-models/3d-mesh-of-a-cloud-707f6e225ea74776b5c1f298160b27ea |
| 6 | Acacia tree | evolveduk (https://sketchfab.com/evolveduk) | CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/) | https://sketchfab.com/3d-models/acacia-tree-bb14c2bb679b4d0bb1c578a27e2ddabf |
| 7 | Som do Fortim (canhão) | Kastenfrosch (https://freesound.org/people/Kastenfrosch/) | [ver na página do som] | https://freesound.org/people/Kastenfrosch/sounds/162455/ |
| 8 | Som do Monte Verde (vento) | FunWithSound (https://freesound.org/people/FunWithSound/) | [ver na página do som] | https://freesound.org/people/FunWithSound/sounds/390740/ |

Os modelos foram apenas redimensionados e posicionados em cima dos cubos. O modelo 4 é usado só neste trabalho escolar, sem fins comerciais.

![Palmeira](img/palmeira.png)
![Barco de pesca](img/barco.png)
![Bandeira pirata](img/bandeira.png)
![Montanha](img/montanha.png)
![Nuvem](img/nuvem.png)
![Acácia](img/acacia.png)

## 4. Modelos feitos por mim
Todos foram feitos no Unity com formas básicas (3D Object), agrupadas e coloridas com materiais próprios.

- **Fortim** (`FortimModel`): um cubo largo e baixo para o corpo e quatro cilindros para as torres, com um material de cor areia e outro verde.
- **Canhão** (`Cannon`): um cilindro deitado para o cano e duas esferas escuras para as rodas.
- **Montinho verde** (`SelfMountain`): três cubos verdes empilhados em degraus, a representar o monte.
- **Nuvens** (`SelfClouds`): seis esferas brancas agrupadas.

![Fortim](img/forte.png)
![Canhão](img/canhao.png)
![Montinho](img/montinho.png)
![Nuvens](img/nuvens.png)

## 5. Porquê estas atrações
**Fortim d'El Rei (Mindelo).** Optei pelo forte porque representa um momento historico da evolução dos primordios da minha ilha natal. O canhão e o som de disparo representam a função de defesa do forte. O barco de pesca e a palmeira lembram o porto e o ambiente de Mindelo, e a bandeira pirata dá um toque de história marítima. A curiosidade na quarta face diz que o forte foi erguido em 1852 para defender o Porto Grande e a cidade. Wikipédia (https://pt.wikipedia.org/wiki/Fortim_d%27El-Rei).

**Monte Verde (São Vicente).** É o ponto mais elevado da ilha, com 750 metros de altitude, a cerca de 8 km a leste de Mindelo, segundo a Wikipédia (https://pt.wikipedia.org/wiki/Monte_Verde_(Cabo_Verde)). A montanha, as nuvens e a acácia representam a paisagem do cume, e o som do vento lembra o ambiente lá em cima. Escolhi este monte não só por ser o maior da ilha, mas também pelo facto de ser um dos locais que mais frequentei durante momentos de passeio, exploração e aventura na minha infancia/juventude. 

## 6. Reflexão

Fazer este projeto mostrou-me que a realidade aumentada é mais simples de começar do que eu imaginava, mas mais exigente de acertar. Com Unity e Vuforia, um cubo de papel impresso passa a ser um objeto com modelos, som, luz, meteorologia e hora em tempo real. Ao mesmo tempo, vi que cada pequeno detalhe conta: o Vuforia exigiu uma versão mínima de Android, o endereço da API do tempo teve de usar https, e a escala dos modelos tinha de ser ajustada ao tamanho real do cubo. Tive também mais dificuldade em obter um reconhecimento estável do Class Cube do que do Merge Cube, o que me fez perceber como a qualidade da impressão, a luz e a câmara influenciam o resultado.

Acho que este tipo de AR pode tornar-se popular com óculos de realidade aumentada, mas só se resolver alguns problemas. A maior vantagem dos óculos é não ser preciso segurar o telemóvel: as mãos ficam livres para rodar o objeto, e o conteúdo aparece à frente dos olhos, em qualquer sítio. Isso torna a experiência mais natural, sobretudo para aprender ou para visitar lugares. Imagino também vários objetos virtuais ao mesmo tempo, em cima de uma secretária ou de uma sala de aula, sem ecrãs a competir pela atenção.

Há porém limitações importantes. O primeiro é o preço e o peso dos óculos, que ainda são caros e pouco confortáveis para uso diário. O segundo é a bateria, porque seguir objetos pela câmara gasta muita energia. O terceiro é depender de um marcador físico: no meu projeto, sem o cubo à frente da câmara não aparece nada, e com má luz o reconhecimento falha. Para ser popular, a AR terá de reconhecer o ambiente sem precisar de marcadores. Por fim, há a questão da privacidade, porque uns óculos com câmara sempre ligada gravam o que as pessoas fazem à volta.

Que objetos ganhariam com AR? Penso primeiro em souvenirs e turismo: um cubo ou um cartão postal que mostre o monumento em 3D, com informação sobre a sua história, seria uma boa lembrança de Cabo Verde, e foi o que tentei fazer com o Fortim e o Monte Verde. Penso também em mapas e guias de cidade, que mostrariam o caminho e informação à medida que se anda. Na educação, um modelo do sistema solar, de uma célula ou de uma máquina ganha muito quando se pode rodar e ver por dentro. E nos brinquedos e jogos de tabuleiro, o AR pode juntar o mundo físico com personagens e efeitos.

Em conclusão, penso que este tipo de AR tem futuro nas áreas do turismo, da educação e do entretenimento. A popularidade dependerá de os óculos ficarem mais leves e baratos, e de a tecnologia deixar de precisar de marcadores. Este projeto deu-me uma boa base prática para continuar a explorar o tema.

## 7. Screenshots
![Cubo 1 Hora](img/merge_hora.jpg)
*Legenda: Registando Horário*

![Cubo 1 de cabeça para baixo (luz laranja)](img/merge_invertido.jpg)
*Legenda: Merge Invertido*

![Cubo 1 Meteorologia](img/merge_tempo.jpg)
*Legenda: Registando Clima*
