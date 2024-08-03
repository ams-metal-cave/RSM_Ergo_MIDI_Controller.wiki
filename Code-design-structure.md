Welcome to the RSM_Ergo_MIDI_Controller wiki!

Na opstarten MCU:
1) op lCD naam controller + versie code
2A) normale running mode midi controller: geen knoppen oid gebruiken
    knoppen/fader/draaiknoppen versturen MIDI codes + verstuurde code/ waarde wordt getoond op LCD 2x16 I2C
2B) setting mode: encoder drukknop 3 sec ingedrukt houden
    2B.1) draaiknoppen, slider:
            - MIDI kanaal (global of custom)
            - MIDI CC
                 * Controller nummer
                 * Minimum value
                 * Maximum value
            - Pitch bend up
            - Pitch bend down
            - Pitch bend full range
            - Channel aftertouch
            - Program change
    2B.2)  Drukknoppen:
            - MIDI kanaal (global of custom)          
            - MIDI CC (0 <--> 127)
                * Toggle of aan/uit
            - MMC codes (transport)
            - Note on/off
                * Note nummer
                * Velocity
                * Toggle of aan/uit
    2B.3) Global settings
             - MIDI kanaal 
             - Tempo BMP


Setting mode:  
 bediening met rotery encoder: draaien met of tegen de klok + selectie via drukknop encoder
 
 Setting mode melding op scherm 2 sec.
 menu structuur: 1) draaiknp/fdr wijzigen 2) drukknop 3) global settings 4) exit setting mode

 per menu stap: aanpassen waarden. Uit deze menu stap: via exit knop