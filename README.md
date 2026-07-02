# ss_homeworks

Raccolta di esercitazioni STM32 (STM32CubeIDE, scheda NUCLEO-F401RE) svolte per il corso di Sensori e Sistemi Embedded. Ogni cartella `homeworkNN/` contiene uno o più progetti STM32CubeIDE completi e indipendenti.

## Indice

| Homework | Progetto | Contenuto |
|---|---|---|
| [homework02](homework02) | `main (a).c` | GPIO in interrupt (EXTI): gestione pulsanti/LED tramite callback `HAL_GPIO_EXTI_Callback` |
| | `main (b).c` | Generazione PWM con timer (`HAL_TIM_PWM_Start`) |
| [homework03](homework03) | `homework2.2` | Riproduzione di una melodia tramite buzzer, timer e delay basato su interrupt |
| | `project2.3` | Stessa melodia, riprodotta pilotando direttamente il PWM del timer |
| [homework04](homework04) | `homework4.2` | Scorrimento di nomi su display LCD (driver PMDB16) via interrupt su timer |
| | `project3.2` | Contatore su UART con stampa formattata (`snprintf`) |
| [homework05](homework05) | `homework5.1` | Ricezione UART in DMA e stampa a display LCD (echo) |
| | `project4.2b` | Acquisizione ADC in interrupt, triggerata da timer |
| | `project4.2c` | Lettura di una tensione e visualizzazione su display LCD |
| [homework06](homework06) | `project4.3a` | Calcolo del full-scale range e della risoluzione ADC, acquisizione in interrupt |
| | `project4.3b` | Acquisizione ADC in DMA circolare su buffer, triggerata da timer |
| [homework07](homework07) | `homework_07.1` | Termometro I2C (sensore LM75B): lettura a 11 bit in interrupt, conversione binario→Celsius, gestione del bug noto dei sensori LM75B |
| [homework08](homework08) | `project6.1b` / `project6.1c` | Rilevamento automatico di un accelerometro I2C (LIS2DE / LIS2DE12) tramite probing dell'indirizzo I2C |
| [homework09](homework09) | `homework_09` | Trasmissione di caratteri su matrice di LED via SPI (DMA) alternati da un timer interrupt |
| [homework10](homework10) | `Homework 10 Keyboard` | Lettura di una tastiera a matrice 4×4 via GPIO e timer |
| | `project11.1` | Lettura di un encoder rotativo tramite timer in modalità encoder |
| [homework11](homework11) | `homework_11` | Tastiera a matrice 4×4 con visualizzazione su display LCD e trasmissione su UART |

## Hardware e ambiente

- Scheda: **STM32 NUCLEO-F401RE** (MCU STM32F401RETx, Cortex-M4)
- IDE: **STM32CubeIDE** (progetti generati con STM32CubeMX)
- Periferiche coinvolte a seconda dell'esercizio: GPIO/EXTI, TIM (base, PWM, encoder), ADC (interrupt/DMA), UART (polling/interrupt/DMA), I2C, SPI (DMA)
- Alcuni progetti usano un driver LCD custom (`PMDB16_LCD.c/.h`) per un display a caratteri

## Come aprire un progetto

1. Installare **STM32CubeIDE**.
2. `File` → `Import` → `Existing Projects into Workspace`.
3. Selezionare la cartella del progetto desiderato (es. `homework07/homework_07/homework_07.1`), che contiene i file `.project` / `.cproject` di Eclipse/STM32CubeIDE.
4. Il progetto si apre con la configurazione hardware già definita nel relativo file `.ioc`. All'apertura, STM32CubeIDE rigenera automaticamente i driver vendor (cartella `Drivers/`, CMSIS + HAL) leggendo il file `.ioc` — **non serve** che siano presenti nel repository (vedi nota sotto).
5. Compilare (`Project` → `Build Project`) e flashare sulla NUCLEO-F401RE tramite ST-LINK.

## Note sulla struttura del repository

- **`Drivers/` (CMSIS e HAL) non è incluso nel repository.** Sono file vendor generati automaticamente da STM32CubeMX/STM32CubeIDE a partire dal file `.ioc` di ciascun progetto: identici in tutti gli homework, pesano diversi MB e sono facilmente rigenerabili — includerli avrebbe solo appesantito il repo senza aggiungere informazione. Alla prima apertura del progetto in STM32CubeIDE vengono ricreati automaticamente.
- **Le cartelle `Debug/`/`Release/` (output di build: `.o`, `.elf`, `.map`, ecc.) sono escluse tramite `.gitignore`.**
- Alcuni archivi originali erano stati esportati come `.zip` senza estensione (es. `homework2.2`, `project4.3a`): sono stati estratti e riorganizzati nella struttura di cartelle attuale.
- I file `.DS_Store` e le cartelle `__MACOSX` (residui macOS) sono stati rimossi.
