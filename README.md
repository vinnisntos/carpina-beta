# Carpina (beta)

![Carpinando o lote até a sacola encher](img/carpina.gif)

> O tio te chama pra um bico de R$ 50: carpinar "um lotezinho rapidinho". Só que o lote nunca acaba.

Jogo em primeira pessoa sobre **carpinar mato**. É isso. Você carpe, enche a sacola, vende, compra uma enxada melhor e carpe mais. No caminho tem temporal, vaca do vizinho, carro do ovo, cobra, carrapato, cachorro caramelo e mãe no zap perguntando se você já almoçou.

**É um projeto feito na resenha e pra aprendizado.** Virou um teste pra entender como funcionam os builds da Godot: sair do projeto na engine e chegar num instalador de Windows e num APK que roda fora da minha máquina. Não é um produto pronto, então espere bug. Se achar um, me conta.

| | |
|---|---|
| ![O quintal do Tio DJ](img/quintal.jpg)<br>O "lotezinho rapidinho" | ![Vaca no meio do mato](img/vaca.jpg)<br>A vaca do vizinho veio ajudar (não veio) |
| ![Carro do ovo](img/carro_do_ovo.jpg)<br>Olha o ovo | ![Raio caindo no lote](img/tempestade.jpg)<br>Enxada de ferro, campo aberto. Confia |

![A casa do Tio DJ de noite](img/noite.jpg)

## Baixar

**[Baixar a versão mais recente](https://github.com/vinnisntos/carpina-beta/releases)**.

- **Windows:** baixe o `Carpina-Setup` e abra. Não precisa de senha de administrador.
- **Android:** baixe o `Carpina-Android` (.apk) no celular, abra e permita instalar apps dessa fonte. Android 7 ou mais novo, 64 bits.

No PC, o Windows vai mostrar "O Windows protegeu o computador", porque o instalador ainda não tem assinatura digital. Clique em **Mais informações** e depois em **Executar assim mesmo**.

| | Precisa de |
|---|---|
| Sistema | Windows 10 ou 11, 64 bits, ou Android 7+ (arm64) |
| Espaço | 400 MB |
| Vídeo | PC testado numa RTX 3050; Android testado em emulador. Se travar, vá em Opções > Vídeo e escolha a qualidade Baixa |

## Controles

| Ação | Tecla |
|---|---|
| Andar / correr / agachar | WASD / Shift / Ctrl |
| Carpinar / golpe pesado | Clique / segurar o botão direito |
| Afiar a enxada / beber água | F / Q |
| Vender e interagir | E |
| Celular | Tab |
| Trocar de enxada | 1 a 6 |

No celular os botões ficam na tela. Funciona com controle. As teclas podem ser trocadas em Opções > Controles.

## Achou um bug?

Abra uma [issue](https://github.com/vinnisntos/carpina-beta/issues/new/choose) contando o que aconteceu. Ajuda muito saber a sua placa de vídeo e mandar um print.

## Como foi feito

- **Godot 4.7** com GDScript, o mesmo projeto pros dois builds (Windows e Android)
- **Blender** com scripts em Python pra gerar parte dos modelos
- **Inno Setup** pro instalador, e cada beta publicada com o SHA-256 dos arquivos
- Testes automáticos e prints de conferência antes de cada build
- Implementação com ajuda de IA (Claude e Codex)

O código fica num repositório privado. Aqui é só a beta.

## English

A just-for-fun learning project, made to understand how Godot builds work. First-person game about weeding a plot of land that never ends. Download the installer from [Releases](https://github.com/vinnisntos/carpina-beta/releases). Windows will warn that the installer is unsigned: click **More info**, then **Run anyway**. On Android, download the `.apk` and allow installing from this source. The game is available in English.

## Créditos

Texturas e modelos da [Poly Haven](https://polyhaven.com) (CC0), gravações CC0 e de domínio público, trator de Work With Sounds / Museum of Municipal Engineering ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0)) e rosnados de Faragó et al., PLoS ONE 2010 ([CC BY 2.5](https://creativecommons.org/licenses/by/2.5)), editados, fontes Lilita One e Nunito (OFL). Feito com [Godot](https://godotengine.org).
