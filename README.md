# Treino Doomsday · Doomsday Trainer

**[Português](#português)** · **[English](#english)**

![Ecrã inicial e uma pergunta do modo 6 / Home screen and a mode 6 question](docs/screenshot.png)

---

## Português

Um jogo de treino para aprender o **Algoritmo Doomsday** de John Conway: descobrir de cabeça o dia da semana de qualquer data. O jogo treina cada peça do método em separado e junta-as no fim. Usa repetição espaçada (o que erras volta mais tarde na ronda e sai mais vezes nas rondas seguintes), dá medalhas por rondas sem erros e rápidas, e, ao arrancar, verifica milhares de datas contra uma referência independente (Julian Day Number) antes de deixar jogar.

Autor: **Renato Teixeira**

### Modos

1. **Números dos dias**: associar cada dia da semana ao seu número (domingo = 0 … sábado = 6).
2. **Âncoras gregorianas**: dia âncora de cada século gregoriano, de 1500 a 4900.
3. **Âncoras julianas**: dia âncora de cada século do calendário juliano, de 0 a 1500.
4. **Dias doomsday**: o dia "doomsday" de cada mês (4/4, 6/6, 8/8, 9/5, …), incluindo janeiro e fevereiro em anos bissextos.
5. **Doomsday do ano**: dado um ano, dizer em que dia da semana cai o seu doomsday.
6. **Data completa**: dada uma data, dizer o dia da semana.
7. **Passo a passo**: uma data resolvida em três passos (âncora do século → doomsday do ano → dia da semana), com os erros contados por passo.

### Jogar online

**https://cappuccino27-c.github.io/doomsday-trainer/**

### Descarregar e jogar sem internet

1. Nesta página do GitHub, carrega em **Code → Download ZIP**.
2. Extrai o ZIP para uma pasta à tua escolha.
3. Abre **`index.html`** com duplo clique.

Funciona em Windows, macOS e Linux, em qualquer browser recente. Não precisa de instalar nada nem de internet: as fontes vêm incluídas na pasta `fonts/`.

### Onde fica guardado o progresso

O progresso (estatísticas, medalhas e dados da repetição espaçada) fica guardado no **armazenamento local do browser** (`localStorage`), no teu PC. Não é enviado para lado nenhum.

- **Versão online:** fica guardado nesse browser, para o endereço do jogo.
- **Versão descarregada:** fica guardado nesse browser, para ficheiros locais. No **Firefox**, o progresso fica associado ao caminho exato do ficheiro: se moveres ou mudares o nome da pasta, o jogo começa do zero.
- Limpar os dados de navegação, ou usar uma janela privada, apaga o progresso ou impede que fique guardado.

**Exportar / importar:** no fundo do ecrã inicial há dois botões. **Exportar progresso** descarrega um ficheiro `.json` com todo o teu progresso. **Importar progresso** lê esse ficheiro e substitui o progresso atual. Usa-os para mudar de pasta, de browser ou de PC, ou para passar da versão descarregada para a online (e vice-versa), sem perder nada.

### Licença / License

O código está sob a licença **MIT**: ver [LICENSE](LICENSE).

As fontes incluídas em `fonts/` (Barlow Condensed e IBM Plex Sans / IBM Plex Mono) **não** estão sob a licença MIT: mantêm a sua própria licença, a **SIL Open Font License 1.1**. Ver [fonts/OFL.txt](fonts/OFL.txt).

---

## English

A training game for learning John Conway's **Doomsday Algorithm**: working out the day of the week for any date in your head. The game drills each part of the method on its own and then puts them together. It uses spaced repetition (items you miss come back later in the round and show up more often in later rounds), awards medals for fast rounds with no mistakes, and, on startup, checks thousands of dates against an independent reference (Julian Day Number) before letting you play.

The interface is in Portuguese (Portugal).

Author: **Renato Teixeira**

### Modes

1. **Day numbers**: match each weekday to its number (Sunday = 0 … Saturday = 6).
2. **Gregorian anchors**: the anchor day of each Gregorian century, from 1500 to 4900.
3. **Julian anchors**: the anchor day of each Julian-calendar century, from 0 to 1500.
4. **Doomsday dates**: each month's "doomsday" date (4/4, 6/6, 8/8, May 9, …), including January and February in leap years.
5. **Year doomsday**: given a year, name the weekday its doomsday falls on.
6. **Full date**: given a date, name the day of the week.
7. **Step by step**: one date solved in three steps (century anchor → year doomsday → weekday), with mistakes counted per step.

### Play online

**https://cappuccino27-c.github.io/doomsday-trainer/**

### Download and play offline

1. On this GitHub page, click **Code → Download ZIP**.
2. Extract the ZIP to any folder.
3. Double-click **`index.html`**.

Works on Windows, macOS and Linux, in any recent browser. Nothing to install and no internet needed: the fonts are bundled in `fonts/`.

### Where your progress is saved

Your progress (statistics, medals and spaced-repetition data) is saved in the **browser's local storage** (`localStorage`) on your own computer. It is never sent anywhere.

- **Online version:** saved in that browser, for the game's address.
- **Downloaded version:** saved in that browser, for local files. In **Firefox**, progress is tied to the exact file path: if you move or rename the folder, the game starts from scratch.
- Clearing browsing data, or using a private window, deletes your progress or prevents it from being saved.

**Export / import:** at the bottom of the home screen there are two buttons. **Exportar progresso** (Export progress) downloads a `.json` file with all your progress. **Importar progresso** (Import progress) reads that file and replaces your current progress. Use them to move to another folder, browser or computer, or to switch between the downloaded and online versions, without losing anything.

### License

The code is released under the **MIT** license: see [LICENSE](LICENSE).

The fonts bundled in `fonts/` (Barlow Condensed and IBM Plex Sans / IBM Plex Mono) are **not** MIT-licensed: they keep their own license, the **SIL Open Font License 1.1**. See [fonts/OFL.txt](fonts/OFL.txt).
