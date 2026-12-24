# A câmera do iPhone 17 comum, medida por dentro

**Apple Log, ProRes, open gate, foco, som e limites reais. Testes no aparelho, dezembro de 2026.**

> **English summary.** The base iPhone 17 (iPhone18,3, iOS 27.3) does not advertise Apple Log in any capture format, but its camera pipeline delivers real Apple Log and Apple Log 2 in every 10-bit format once the app-side check is bypassed. I tested 113 formats across the three cameras (the front one in two modes): all 35 10-bit formats record Log with autofocus and sound; none of the 78 8-bit formats do. ProRes 422 holds up to 4K30. Log is tone-accurate against sensor RAW (median error 0.015 stop) but it is not unprocessed: iOS applies noise reduction before recording. Requesting one Bayer RAW photo per frame yields unprocessed 4032×3024 14-bit footage at a steady 24 fps (480 of 480 frames in 20 s). For stills, Apple's processed photos stay sharpened in every mode I tried, but developing 4 Bayer RAW frames with Apple's version 9 decoder and averaging them in-app gave less noise than Apple's best-quality photo in my test scene. All 16 Photographic Styles, and the texture and grain looks announced for the iPhone 18 Pro, also run on this phone through Apple's own undocumented code. One phone, one iOS version. Full data in [`dados/formatos.csv`](dados/formatos.csv).

A Apple não oferece Apple Log no iPhone 17 comum, e o que se lê na internet é que ele não grava. Eu tenho um, trabalho com vídeo e queria saber o que a câmera faz de verdade. Fiz um app de teste e fui medindo.

O iPhone 17 grava Log. Também grava ProRes, open gate na frontal e duas câmeras ao mesmo tempo. E tem limites que ninguém me contou, como o Log chegar com o ruído já reduzido pelo iOS.

## O que descobri

| Pergunta | Resposta |
|---|---|
| Grava Apple Log? | Sim, nos 35 formatos de 10-bit. Precisa de um app que contorne a checagem do iOS |
| Grava Apple Log 2? | Sim, nos mesmos 35 |
| Grava Log em 8-bit? | Não, em nenhum dos 78 formatos |
| ProRes 422? | Sim, até 4K a 30 fps. A 60 perde cerca de um terço dos quadros |
| Open gate em Log? | Só na frontal, em 3840×3840 |
| Open gate traseiro? | 4032×3024 a 30 fps, só em 8-bit Rec.709 e sem estabilização |
| Câmera lenta em Log? | Não. 120 e 240 fps só existem em 8-bit |
| Log com estabilização? | Sim, inclusive no Cinema. A exceção é um formato frontal, 3088×2316 |
| Log é imagem sem processamento? | Não. O iOS reduz o ruído antes de gravar |
| Dá para desligar essa redução? | No Log, não achei como. Filmando em RAW pela câmera de foto, ela não existe |
| Filmar em RAW? | Sim, pela câmera de foto: 4032×3024 a 24 fps, 20 segundos sem buraco. ProRes RAW, não |
| Foto sem o visual de iPhone? | Sim, somando 4 RAWs no motor novo da Apple, com menos grão que a foto pronta |
| Estilos da Apple em outro app? | Sim, os 16, com Tom, Cor e Intensidade |
| Texturas e grão do iPhone 18 Pro? | Sim, com o código da própria Apple, que já está dentro do iOS 27 do iPhone 17 |
| Foto RAW de 48 MP? | Não. O RAW traseiro é de 12 MP, e os 48 só saem em HEIC |
| Foto com o Log ligado? | Não. O iOS recusa |

## Como testei

O aparelho é um iPhone 17 comum (identificador `iPhone18,3`) com iOS 27.3. O app foi escrito em Swift e Objective-C sobre o AVFoundation, a biblioteca de câmera da Apple. Escrevi o código e as análises com ajuda do Claude Code, e as medidas saíram dos arquivos e dos quadros gravados neste aparelho.

Três regras valeram para tudo:

1. **O que a API declara não conta como resultado.** Só entrou como "funciona" o que gravou um arquivo, ou entregou quadros, que eu pude medir.
2. **Take curto não prova codec.** Em takes de 1,6 segundo o ProRes passava em quase tudo. Em 20 ou 30 segundos, vários desses formatos perderam quadros. Os limites de ProRes deste texto vêm dos takes longos.
3. **Quando não testei, está escrito "não testado".**

Uma sala a cerca de 35 graus pesou nos números de limite. O iPhone passou parte dos testes no estado térmico "sério", o segundo mais alto do iOS. Num ambiente mais fresco, os formatos no limite podem se sair melhor.

## Como o Log foi liberado

Cada formato da câmera informa ao app quais espaços de cor aceita. No iPhone 17 comum, nenhum dos 273 formatos que a API lista inclui Apple Log. Essa lista repete o mesmo tamanho em variantes de cor e inclui a câmera dupla. Tirando as repetições, sobram os 113 formatos diferentes que testei. Se o app pede Log mesmo assim, o iOS recusa.

Essa recusa acontece dentro do próprio app, antes de o pedido chegar à câmera. Trocando, só dentro do app, a resposta de `supportedColorSpaces`, o pedido passa e a câmera entrega Log:

```objc
// Só afeta o próprio app. Não altera o sistema.
SEL sel = @selector(supportedColorSpaces);
Method m = class_getInstanceMethod(AVCaptureDeviceFormat.class, sel);
NSArray *(*orig)(id, SEL) = (void *)method_getImplementation(m);
method_setImplementation(m, imp_implementationWithBlock(^NSArray *(id me) {
    return [orig(me, sel) arrayByAddingObjectsFromArray:
        @[@(AVCaptureColorSpace_AppleLog), @(AVCaptureColorSpace_AppleLog2)]];
}));
```

Depois disso basta escolher um formato de 10-bit (`x420`) e definir `activeColorSpace`. Não é jailbreak e o sistema continua intacto. Mas é um comportamento que a Apple não documenta. Uma atualização do iOS pode fechar o caminho, e a regra 2.5.1 da App Store só permite APIs públicas.

O mesmo truque não funciona para tudo. Tentei com a API de armazenamento externo e o serviço do sistema recusou.

### É Log de verdade?

Uma imagem lavada qualquer poderia enganar o olho. Comparei cada curva com uma foto RAW da mesma cena, em 827 pontos e ao longo de 6 stops de luz:

| Curva | Erro mediano contra o RAW |
|---|---|
| Apple Log 2 | 0,012 stop |
| Apple Log | 0,015 stop |
| HLG | 0,132 stop |

O HLG erra mais porque passa pelo tratamento de tom do iOS. O Log segue a luz do sensor.

As constantes da curva batem com as do documento técnico da Apple, e os arquivos saem com as etiquetas oficiais: `com.apple.rec2020.apple-log` e `com.apple.apple-wide-gamut.apple-log`. Também medi a conversão de cor entre Log 2 e Log. A maior diferença para a matriz oficial, em qualquer coeficiente, foi de 0,024.

As duas curvas são idênticas em tom. O que muda é o espaço de cor: o Log usa BT.2020, e o Log 2 usa o Apple Wide Gamut, que é maior.

## Formatos

| Modo | Log e Log 2 | Estabilização | HEVC | ProRes 422 | Fps máximo |
|---|---|---|---|---|---|
| 4K 16:9 traseira (1× e 0,5×) | sim | sim | sim | até 30 fps | 60 |
| 4:3 traseira, 1920×1440 | sim | sim, menos a Máxima | sim | sim | 60 |
| Open gate traseiro, 4032×3024 | não | não | sim | instável | 30 |
| 4K frontal, deitado ou em pé | sim | sim | sim | até 30 fps | 60 |
| Open gate frontal, 3840×3840 | sim | sim | sim | até 24 fps | 30 |
| Câmera lenta em 1080p | não | só a Padrão | sim | até 120 fps | 240 |

Foco automático e som funcionaram em todos os 113 formatos. A tabela completa, com cada modo de estabilização, está em [`dados/formatos.csv`](dados/formatos.csv).

O divisor é a profundidade de cor. Se o formato existe em 10-bit, aceita Log. Isso explica por que o open gate traseiro e a câmera lenta ficam de fora: neste aparelho os dois só existem em 8-bit.

### O formato frontal que se diz quadrado

A frontal anuncia um formato de 4032×4032 em 8-bit. Ele não entrega quadro quadrado, só 4:3 ou 3:4. Um app que confie no tamanho anunciado grava a imagem esticada em 33%, e o meu fez isso até eu notar a deformação na tela. O open gate quadrado de verdade é o 3840×3840.

### O fps que o iOS ignora

Trocar entre 24, 25 e 30 fps no mesmo formato, com a câmera ligada, às vezes não tem efeito. O iOS aceita o pedido, não devolve erro, e o sensor continua no ritmo antigo. Reiniciar a sessão resolve. Meu app passou a medir os quadros depois de cada troca e a reiniciar quando necessário: acertou 32 trocas em 32, das quais 12 precisaram da correção.

O sensor também arredonda taxas fracionárias:

| Pedido | Entregue |
|---|---|
| 23,976 | 23,999 |
| 24 | 23,999 |
| 25 | 25,000 |
| 29,97 | 29,962 |
| 30 | 30,002 |
| 59,94 | 59,937 |
| 60 | 60,00 |

Não consegui 23,976 exato pela câmera.

## ProRes e HEVC

| Gravação | Duração | Resultado |
|---|---|---|
| ProRes 4K 30 em Log | 30 s | nenhum quadro perdido |
| HEVC 4K 60 em Log | 30 s | nenhum quadro perdido |
| ProRes 4K 24 com Cinema | 20 s | nenhum quadro perdido |
| ProRes 4K 60 em Log | 30 s | perdeu cerca de um terço |
| ProRes open gate frontal a 24 em Log | 30 s | 4 takes sem perda |
| ProRes open gate frontal a 24, iPhone quente | 20 s | perdeu 17 quadros |
| ProRes open gate frontal a 30 em Log | 30 s | perdeu 3 quadros |
| ProRes open gate traseiro a 24 | 20 s | um take sem perda, outro com 42 perdidos |
| ProRes open gate traseiro a 30 | 20 s | perdeu 137 quadros |
| HEVC open gate traseiro a 30 | 20 s | nenhum quadro perdido, em 2 takes |
| HEVC e ProRes 1080p a 120 | 20 s | nenhum quadro perdido |
| HEVC 1080p a 240 | 20 s | perdeu 1 ou 2, no primeiro décimo de segundo |
| ProRes 1080p a 240 | 20 s | perdeu 1.676 quadros |

As linhas sem "Log" foram gravadas em Rec.709.

O limite do ProRes fica perto da vazão de 4K a 30 fps. Os modos próximos desse teto mudam de resultado conforme a temperatura.

Para colorir, comparei os dois codecs com os mesmos quadros e uma referência sem compressão, em 4K 24. Subindo 3 stops na correção, ficaram iguais a olho nu, até em ISO 3200. O HEVC a 200 Mbps, com todos os quadros completos, perdeu uns 5% da textura mais fina. O ProRes perdeu de 1 a 2% e ocupou 2,4 vezes o espaço.

## Log é o mais perto do RAW?

No tom, sim. No ruído, não.

Fotografei e filmei a mesma cena parada com o mesmo ISO e a mesma velocidade. Converti o RAW para o tamanho de 4K do jeito mais simples possível, sem redução de ruído, e comparei os dois:

| | RAW em 4K | Log em 4K | Diferença |
|---|---|---|---|
| Ruído sobre o sinal, ISO 200 | 3,29% | 0,94% | 3,5 vezes menos no Log |
| Ruído sobre o sinal, ISO 1600 | 9,83% | 1,75% | 5,6 vezes menos no Log |
| Só o ruído grosso, ISO 200 | 0,48% | 0,10% | 4,8 vezes menos no Log |
| Só o ruído grosso, ISO 1600 | 1,49% | 0,28% | 5,3 vezes menos no Log |

O ruído grosso é a medida mais reveladora, porque reduzir a imagem ou suavizar o detalhe fino quase não mexe nele. A sobra de ruído também se repete em parte de um quadro para o outro. Isso sugere que o iOS mistura quadros vizinhos, mas é interpretação minha. Medi nos quadros antes da compressão, então o codec não tem culpa. A minha conversão de RAW é simples, e por isso os fatores são aproximados.

Procurei um jeito de desligar:

- A API de redução de ruído em pouca luz do iOS 27 não é aceita em nenhum formato deste iPhone.
- O tom global (`isGlobalToneMappingEnabled`) muda a imagem em HLG e praticamente não altera o Log.
- O HDR de vídeo quase não mudou nada, nem em Log nem em HLG.
- A correção de distorção da 0,5× pode ser desligada em Log. As bordas do quadro se deslocam uns 21 pixels em 4K. Ela vem ligada na 0,5× e na frontal, e não existe na 1×.

Exposição, foco e balanço de branco obedecem quando você trava.

O Log também chega com um leve realce de nitidez, de uns 10% nos detalhes médios em 4K. É pouco. Quem denuncia a imagem de celular aqui é a limpeza.

## Filmar em RAW com o iPhone 17

O caminho oficial está fechado. A câmera só oferece quadros de vídeo já processados, e o iPhone 17 não tem o codificador de ProRes RAW. Pedi os formatos crus na saída de vídeo e o iOS recusou todos.

A câmera de foto, porém, entrega RAW puro. Então pedi uma foto RAW a cada quadro:

| Teste | Resultado |
|---|---|
| 24 fps por 20 segundos | 480 pedidas, 480 recebidas, nenhum buraco |
| Ritmo máximo por 8 segundos | 237 fotos, cerca de 30 por segundo |
| 24 fps gravando o sinal inteiro no iPhone, 4 segundos | 96 de 96, a 24,000 fps |

Cada quadro tem 4032×3024 pontos em 14 bits. O ruído de um não se repete no seguinte, o que indica que o iOS não mistura quadros nem limpa a imagem. O som do obturador pode ser desligado, e a prévia continuou rodando a 24 fps.

Revelei os quadros sem redução de ruído e sem nitidez, com a cor ajustada à do Log. A diferença mediana de cor foi de 0,023 stop. O que sobra é textura:

![Recortes ampliados da mesma cena: Log do iOS à esquerda, RAW filmado à direita](img/log-e-raw.jpg)

O Log deixa as superfícies lisas e com contornos desenhados. O RAW tem grão fino e uniforme. É também o único jeito que encontrei de ter o open gate traseiro com mais de 8 bits.

Os custos são grandes:

- São 25 MB por quadro, uns 37 GB por minuto sem compressão. Um app usável teria de revelar e comprimir durante a gravação, e isso não foi testado.
- As altas luzes estouram cerca de 0,9 stop antes do Log, numa estimativa pela escala de cor.
- Não há estabilização do iOS nesse caminho, e o teto é de 30 fps.
- Só testei a 1×, com a cena parada, por até 20 segundos.

## Estabilização

Todo modo corta a borda e amplia o que sobra. Esta é a área da imagem que resta:

| Modo | 1× em 4K | 1× em 4:3 | 0,5× em 4K | Frontal open gate | Frontal 4K 60 | Atraso interno |
|---|---|---|---|---|---|---|
| Padrão | 82% | 82% | 84% | 83% | 85% | 0,05 a 0,1 s |
| Cinema | 75% | 70% | 76% | 69% | 73% | cerca de 0,6 s |
| Cinema+ | 75% | 69% | 76% | 69% | 73% | 1,1 a 1,6 s |
| Máxima | 66% | não tem | 76% | 59% | 62% | 1,1 a 1,6 s |
| Baixa latência | não tem | não tem | não tem | 69% | 70% | 0,05 a 0,065 s |

O atraso é de processamento e não aparece no arquivo: o som sai sincronizado.

Balançando o iPhone na mão, sentado, comparei a imagem com o giroscópio. Sobrou 63% do balanço no Padrão, 52% no Cinema, 41% na Máxima e 33% no Cinema+. Foi uma passada por modo, então a ordem entre os dois últimos precisa de repetição.

Dois avisos. A baixa latência entregou cerca de um quarto dos níveis de tom dos outros modos, o que equivale a 8-bit dentro de um arquivo de 10-bit. E o Cinema a 120 fps perdeu 889 quadros num take de 20 segundos e 2 em outro.

## Foco automático

Os menus de câmera costumam mostrar só automático e manual. O iOS oferece mais do que isso, e as três lentes aceitam tudo desta lista:

- foco contínuo, travado ou em posição manual da lente;
- foco num ponto ou numa área;
- foco suave;
- limite de busca só para perto ou só para longe;
- prioridade para rostos, ligada de fábrica.

A distância mínima declarada é de 2 cm na 0,5×, 15 cm na 1× e 20 cm na frontal.

| Lente | Saindo de perto | Saindo de longe |
|---|---|---|
| 1× | 0,47 s | 0,73 s |
| 0,5× | 1,17 s | 0,33 s |

O foco suave quase não mudou o tempo na 1× (0,51 e 0,76 s). O limite de perto e longe não fez diferença numa cena parada. A medida da frontal não valeu, porque eu estava me mexendo.

O iOS 27 trouxe uma API de rastreamento de foco. Nenhum formato do iPhone 17 a aceita. Forçando, ela liga, mas não prende em nada, e junto com a estabilização Cinema a gravação quebrou.

Todos esses tempos são de cena parada. **Foco em pessoa ou objeto em movimento: não testado.**

## Exposição

**ISO.** Em Log na 1×, a folga nas altas luzes é de 3,4 stops acima do cinza médio até ISO 250, 5 em ISO 800 e 6 em ISO 1600. Baixar o ISO além de 250 não traz mais folga. Filmando em sol forte, vale mais subir o ISO e segurar a luz com um filtro ND, sabendo que o ruído nas sombras sobe.

**Obturador.** A exposição bateu com o valor pedido de 1/24 a cerca de 1/40.000. Existe uma pegadinha: quando a velocidade chega perto da duração do quadro, a luz forte estoura 0,9 stop antes. Na 1×, 1/48 em 24 fps, 1/60 em 30 e 1/120 em 60 mantêm a folga inteira. A exposição automática em 60 fps cai justamente na faixa ruim. Na frontal a 60 fps, isso aconteceu em todas as velocidades que testei, até 1/120.

**Distorção em movimento rápido.** O sensor lê o quadro em cerca de 6 milésimos de segundo a 60 fps e em 8 a 10 milésimos a 24 fps. A 60 fps, linhas retas entortam cerca de um terço a menos. O Cinema apagou quase toda a distorção na 1× em 4K 24.

## Lentes

**2×.** É um recorte do sensor de 48 MP, com detalhe real: de 4 a 5 dB a mais no detalhe fino que o zoom digital de 1,9×. Grava Log em 4K até 60 fps.

**Macro na 0,5×.** Com o foco colado no objeto, o quadro cobre 41 × 23 mm. Uma moeda de 1 centavo ocupou 73% da altura. A 2 cm de distância, o próprio iPhone faz sombra. De perto, a 1× cobre 160 × 90 mm e a 2×, 85 × 48 mm.

**Várias câmeras juntas.** Gravei a 1× com a frontal em 4K 30, e a 1× com a 0,5× em 4K 24, tudo em Log, HEVC, com um arquivo por câmera e nenhum quadro perdido em 30 segundos. Três câmeras juntas gravam em 1080p a 24 fps. Em ProRes, duas câmeras perderam cerca de 15% dos quadros. Três em 4K passam do limite do aparelho.

**Profundidade.** Atrás, o mapa de profundidade acompanha o Log em 1440p a 60 fps, com 320×240 pontos e distância relativa. Em 4K o iOS desliga o mapa em qualquer cor, inclusive Rec.709. Na frontal ele funciona em 4K 24, com 320×180 pontos e distância em metros.

## Foto

A foto pronta da Apple já chega com o visual de iPhone. Duas chaves diminuem isso, mas nenhuma tira. A foto mais natural que consegui sai do RAW, revelado no próprio app.

### Quanto a Apple mexe

Comparei a foto pronta com o RAW da mesma cena. A Apple reforça os detalhes médios, deixa a cor mais forte e clareia ou escurece regiões da imagem.

| Opção | Tempo até a foto | Força do detalhe médio (RAW = 1) | Saturação |
|---|---|---|---|
| Qualidade máxima | 0,8 s | 1,5 a 1,7 | 0,32 |
| Fusão de fotos desligada | 0,1 s | 1,4 | 0,30 |
| Tom global ligado | 0,1 s | 1,3 | 0,30 |
| RAW revelado no app, motor 8 | 2 a 3,5 s | 0,9 a 1,0 | 0,24 a 0,26 |

O tom global (`isGlobalToneMappingEnabled`) é uma chave pública: a foto passa a usar um quadro só e perde o mapa de brilho HDR. É a foto pronta mais natural que o iOS entrega. A opção sem compressão tem o mesmo tratamento da foto rápida, num arquivo de 49 MB.

A parte local da luz é difícil de separar. Na minha medida, a foto da Apple desvia 0,22 stop de uma curva única. A minha revelação, que só tem curva única, desvia 0,14. O valor real da Apple está na diferença entre as duas.

### Revelar no próprio app

O iOS 27 trouxe uma versão nova do motor que revela RAW, a 9. O cabeçalho da Apple fala em modelos para montar a cor e tirar o ruído, e nos meus testes o grão caiu muito já com um RAW só. O iPhone 17 tem o motor 9, mas usa o 8 por padrão. O app precisa pedir a versão nova (`decoderVersion`).

A receita com que fiquei:

1. Fotografar 4 RAWs seguidos, 1 stop mais escuros, para não estourar os brancos.
2. Revelar cada um no motor 9, com a curva da Apple e a nitidez desligadas.
3. Alinhar e somar.
4. Clarear 1 stop e aplicar uma curva só na imagem inteira.
5. Aplicar uma nitidez leve no fim, quando o grão já caiu.

![Recortes ampliados: foto da Apple, app Moment e a soma de 4 RAWs no motor 9](img/foto-natural.jpg)

Para ter uma régua, fiz a mesma foto com um app de câmera pago, o Moment 1.4.3. Medi tudo com o mesmo método, em pares de fotos iguais. Grão em stops, menor é melhor:

| | Grão na sombra | Grão no meio-tom | Grão no claro | Detalhe médio |
|---|---|---|---|---|
| Foto pronta da Apple | 0,07 | 0,06 | 0,07 | 142 |
| Moment, RAW no motor 8 (padrão) | 0,19 | 0,08 | 0,08 | 96 |
| Moment, RAW no motor 9 | 0,13 | 0,08 | 0,07 | 100 |
| 1 RAW, motor 9, sem nitidez | 0,04 | 0,03 | 0,03 | 82 |
| 12 RAWs, motor 8, 1 stop mais escuros | 0,08 | 0,03 | 0,05 | 85 |
| **4 RAWs, motor 9, a receita acima** | **0,04** | **0,03** | **0,02** | **100** |

O detalhe da Apple é mais alto porque ela reforça contorno. A receita empata em detalhe com o melhor modo do Moment e fica com cerca de um terço do grão. O laranja também gira menos para o amarelo: 2 graus, contra 5 a 6. Em volta do cabo branco, a foto da Apple ainda guarda mais textura que a minha.

É uma cena só, parada, com o iPhone apoiado e luz artificial. Não dá para dizer que vale para qualquer foto.

- **Na 0,5×.** O RAW dessa lente chega com cerca de um terço da luz da 1×, então o app soma 8 em vez de 4. Leva uns 9 segundos e ainda sobra mais grão que na 1×.
- **Um defeito do motor 9.** Ele devolve o canal de transparência com ruído, de 0,84 a 1,20, quando deveria ser sempre 1. Quem usa a imagem direto leva esse ruído para a foto. Fixar o canal em 1 (`settingAlphaOne`) resolve.
- **Tempo.** 4 RAWs chegam em 0,2 segundo. A foto fica pronta em 4,3 a 4,7 segundos, quase tudo revelação. Com 1 RAW no motor 9, leva 1 segundo.
- **Ritmo.** Com dois pedidos abertos por vez, 8 RAWs chegam em 0,3 segundo e 12 em 0,4, sem perda. Quando pedi os oito de uma vez, na maioria das tentativas só 2 ou 3 chegaram.
- **Tremor.** Desloquei e girei os quadros de propósito, até uns 40 pontos, e o app realinhou todos. Com o iPhone na mão, não testado.
- **Movimento na cena.** Pontos que destoam do primeiro quadro quase não entram na soma. Com alguém se mexendo, não testado.
- **Um desconto de luz escondido.** O revelador da Apple subtrai uma quantidade fixa de luz (`shadowBias`, que vem em 5). Como a receita fotografa mais escuro e clareia depois, esse desconto dobrava e fechava os pretos. Em zero, a sombra volta.
- **LUT.** Aceita `.cube` 3D comum, feita para imagem normal. Uma LUT neutra devolveu a mesma foto, com diferença média de 0,2%.
- **Arquivo.** HEIC de 10 bits em Display P3. Uma versão de 8 bits com mapa de brilho HDR também foi gravada.

### As chaves escondidas

Listei os controles de foto que o iOS tem por dentro, incluindo os que a Apple não documenta, e acionei os que pareciam úteis:

| Chave | Resultado |
|---|---|
| Tom global | Funciona, e é pública |
| Fusão de fotos desligada | Funciona, por uma opção antiga |
| Modo noturno | Funciona por chave interna |
| Recorte 1:1, 3:2 ou 16:9 na captura | Funciona por chave interna, mas só corta a 4:3 |
| Zoom sem ampliar | Funciona por chave interna. Em 1,5× entrega os 2688×2016 pontos reais |
| Estilos fotográficos | Pedidos direto, o iOS aceita e ignora. Com a sessão de câmera liberada por dentro, funcionam todos. Ver [Estilos e texturas](#estilos-e-texturas) |
| HDR da foto, turbo, controle de imagem, recorte não destrutivo | O iOS aceita e nada muda |
| Pedir 24 MP direto na 1× | O tamanho existe por dentro, mas a foto sai com 12. Reduzir a de 48 resolve |
| Filtro dentro da captura | Recusado: exige autorização da Apple |
| ProRAW traseiro, RAW em 16:9 | Recusados |

Um app que usa chave interna corre o risco de ser recusado na App Store. A receita de RAW acima só usa recursos públicos.

### Estilos e texturas

Os estilos fotográficos ficam bloqueados para outros apps por uma única pergunta que a sessão de câmera faz ao sistema. Respondendo "sim" a ela (`isSystemStyleEnabled`), o iPhone 17 aplica os 16 estilos na captura. Fiz 160 fotos com os estilos sozinhos e 224 combinações com texturas, e nenhuma falhou.

As texturas e o grão que a Apple anunciou só para o iPhone 18 Pro também estão dentro do iOS 27 do iPhone 17. O app chama esse código da Apple depois da foto. Sem uma foto tirada num 18 Pro para comparar, não posso afirmar que o resultado é idêntico. Contra o app Fotos do próprio iPhone 17, a semelhança ficou entre 0,976 e 0,998, onde 1 é igual.

O halo vermelho da textura Filme só aparece quando o arquivo carrega a luz original da cena. A foto com estilo já traz isso. Para a foto revelada do RAW, o app reconstrói esse mapa.

**Dois limites.** O grão da Apple liga ou desliga, sem meio-termo, então a quantidade ajustável é minha. E a textura Pele Suave só age em rosto.

### A prévia da Apple não mostra a foto

Comparei a tela com a foto pronta, na mesma cena. A diferença está em ΔE: até 2 o olho mal percebe, e acima de 10 parece outra foto.

| Controle, no estilo Padrão | Prévia da Apple | Prévia corrigida |
|---|---|---|
| Tom no mínimo | 12,9 | 5,7 |
| Tom no máximo | 17,5 | 5,5 |
| Cor no mínimo | 11,4 | 2,0 |
| Cor no máximo | 10,5 | 4,4 |
| Tudo em zero | 3,9 | 2,5 |

As duas colunas vêm de sessões diferentes, com os mesmos objetos. Na segunda, a exposição medida ficou fora da conta que montou a correção.

A prévia do sistema quase não reage quando o Tom desce, e reage pouco quando sobe. A foto aplica o controle por inteiro. Fotografei os 16 estilos em seis combinações de exposição e balanço de branco na 1× e em uma na 0,5×, sempre com os mesmos objetos. Com tudo em zero, o erro nos 16 ficou entre 1,1 e 3,7 na 1×, e entre 1,8 e 5,6 na 0,5×. O Tom no mínimo é o pior caso: chega a 7,0 na 1× e a 11,8 na 0,5×.

A diferença tem duas partes. A cor depende do estilo e dos controles, e cabe numa tabela. A luz muda com a lente, com o tamanho da foto e com a cena: a foto de 48 MP sai mais escura que a de 12, cerca de 20 pontos em 255 nos tons médios, e a da 0,5× sai mais clara que a prévia. Por isso o app compara a tela do clique com a foto pronta e ajusta a luz para a próxima. Quando a cena muda muito, ele volta para a curva de partida.

Na tela do iPhone, com a correção final, que já inclui fotos desses mesmos objetos:

| Foto | Primeira | Depois de aprender |
|---|---|---|
| 1×, 12 MP | 1,3 | 1,3 |
| 1×, 48 MP | 4,1 | 2,7 |
| 0,5× | 3,3 | 3,2 |
| 2× | 2,9 | 2,0 |
| Frontal | 4,8 | 4,2 a 4,7 |
| Noite | 4,8 | 5,5 |

A Noite não melhora com o aprendizado. Ela junta vários quadros, e a foto final tem detalhe e contraste que um quadro só da prévia não mostra.

### Resolução

| Pedido | O que chegou |
|---|---|
| HEIC de 48 MP, na 1× e na 0,5× | 48 MP. Os detalhes finos têm quase o dobro do contraste dos de 12 MP na 1×, um ganho bem menor do que "quatro vezes mais pixels" sugere |
| HEIC de 24 MP, reduzindo a de 48 no app | 5712×4284 em 1,7 s. O arquivo de 24 MP do Moment tem o mesmo detalhe de uma foto de 48 reduzida |
| HEIC de 24 MP, na câmera dupla | 12 MP na hora. Com entrega adiada, o iOS promete 5712×4284 e termina o arquivo na Fototeca |
| RAW de 48 MP | 12 MP |
| RAW na 2× | Recusado. O RAW só sai sem zoom |
| RAW da frontal | 3420×4560, ou 15,6 MP. É mais do que a foto pronta, que veio com 12 |
| ProRAW | Só na frontal, 12 MP. Nas traseiras, pulei a checagem do iOS e o serviço de câmera derrubou a sessão |

### Proporção

Em 16:9 a foto tem 4224×2376 pontos e mostra uns 5% a mais de cena no lado maior que a 4:3. O sensor lê uma área de 4224×3024, que não é exatamente 4:3. A foto 4:3 usa a altura inteira e corta os lados. A 16:9 usa a largura inteira e corta em cima e embaixo.

Por isso a 4:3 não tem de onde tirar mais cena: a altura já está toda em uso. Conferi a memória do RAW, e as colunas que sobram ao lado da foto vêm zeradas. Desligar a correção de lente da 0,5× abre só 1%. Para mostrar mais em 4:3, é preciso trocar para a 0,5× ou juntar fotos.

O tamanho de 4224×2376 só existe nos formatos de vídeo, sem RAW.

### Outros modos

- **Exposições em sequência.** Até 8 fotos num pedido. Sete RAWs de −4 a +2 stops saíram com a exposição certa, e três levaram menos de meio segundo.
- **Rajada.** Cerca de 19 fotos prontas por segundo no modo rápido e 3 no equilibrado.
- **Longa exposição.** Até 1 segundo nas traseiras, em RAW e HEIC.
- **Modo noturno.** Não há opção pública para apps. Pela chave interna, a foto demora de duas a três vezes mais e sai com até 30% menos ruído nas sombras. A sala estava iluminada, então falta provar no escuro.
- **Live Photo.** Funciona com HEIC de 12 e 48 MP e com RAW. O vídeo tem 3 segundos em 1920×1440.
- **Flash e cor constante.** Os dois funcionam, e o flash também sai em RAW.
- **Profundidade e recorte de retrato.** Vão dentro da foto na câmera dupla traseira.

### Foto e vídeo no mesmo app

Com o Log ligado, o iOS recusa qualquer foto. Fora do Log, em 4K a 30 fps, dá para tirar uma foto de 4224×2376 sem perder quadro na prévia. Em 4K 60 a foto foi recusada. Alternar entre um modo de foto e um modo de Log funciona, porque basta trocar a configuração da câmera.

## Som

O microfone do iPhone grava em mono, estéreo e espacial junto com o Log. O app grava duas trilhas no mesmo arquivo, uma estéreo e uma espacial de quatro canais, e o DaVinci Resolve abre as duas.

Com um microfone externo, o iOS ignora os modos estéreo e espacial. Uma lapela sem fio na USB-C entrou sozinha, em 48 kHz, e o sincronismo ficou a uns 2 milésimos de segundo do gravador da própria Apple.

## SSD externo

A API da Apple para armazenamento externo não é aceita no iPhone 17 comum. Gravar numa pasta do SSD escolhida pelo app Arquivos funciona.

A porta é USB 2 e entregou de 38 a 40 MB/s. Cabem HEVC em 4K 60, limitado a 250 Mbps, e ProRes LT em 4K 30 ou no open gate frontal a 24. Takes de 60 a 90 segundos saíram sem perder quadro.

## No DaVinci Resolve

O Resolve 21.2.2 reconheceu sozinho Log, Log 2, fps, rotação e as trilhas de som, em HEVC e ProRes. Com o gerenciamento de cor automático, Rec.709, Log e Log 2 da mesma cena abriram com a mesma aparência. O HLG abriu estourado.

Gravei nos arquivos os mesmos campos da câmera da Apple: fabricante, modelo, versão do iOS, data, lente, abertura e distância focal. O Resolve leu fabricante, modelo e versão.

## O que não foi testado

- Foco com pessoa ou objeto em movimento
- Estabilização andando
- Microfone Bluetooth
- Redução de vento com vento de verdade
- Lapela e SSD ligados ao mesmo tempo, com um hub
- Filmar em RAW com movimento, nas outras lentes ou por mais de 20 segundos
- Takes longos, acima de 90 segundos
- Somar RAWs com o iPhone na mão, com algo se mexendo ou no escuro
- Modo noturno no escuro
- O arquivo final de 24 MP
- Som do Live Photo
- Comparação lado a lado com o app Câmera da Apple
- Comparação com um iPhone 17 Pro
- Texturas ao lado de uma foto do iPhone 18 Pro
- A prévia dos estilos na luz do dia e com outros objetos
- Outro iPhone 17, para saber se tudo se repete

Este último ponto vale para o estudo inteiro: medi um aparelho, numa versão do iOS. Se você repetir e encontrar outra coisa, quero saber.

## Dados

[`dados/formatos.csv`](dados/formatos.csv) tem os 113 formatos. Cada linha vale para o fps máximo dela, e nas colunas de recurso:

| Valor | Significado |
|---|---|
| 1 | funciona |
| 0 | não funciona, não existe no formato, ou perdeu quadros demais num take longo |

## Fontes

As especificações de curva e cor vêm dos documentos técnicos "Apple Log Profile White Paper" (setembro de 2023, versão 1.1) e "Apple Log 2 White Paper", que a Apple distribui na área de desenvolvedores junto com as LUTs oficiais. Todo o resto foi medido neste aparelho.
