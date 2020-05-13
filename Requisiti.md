Per poter riprodurre la demo si deve creare un'istanza di Autonomous Transaction Processing (ATP) che possa scalare sul numero di OCPU disponibili.

Nel corso della demo, infatti, abbiamo mostrato come, passando da 2 a 4 a 6 OCPU, il numero di tps cresca quasi linearmente.
Altra importante funzionalità esplorata nella demo è la funzionalità di autoscaling, che in ADB è abilitata per default. Con AutoScaling il numero di OCPU può, se necessario, scalare in autonomia, fino a 3X il settaggio originario, consentendo di supportare 3X il numero originario di tps.

Oltre all'istanza ATP ci vuole un ambiente Linux su cui installare il generatore di carico, basato su SwingBench. Nella demo abbiamo utilizzato una VM LInux creata in OCI, ma volendo si può uare un altro ambiente. Ovviamente si deve fare attenzione, nell'interpretare i risultati, alla possibilità che sia la rete a limitare il numero di tps.

Riassumendo:
- istanza ATP
- VM da cui lanciare Swingbench.


