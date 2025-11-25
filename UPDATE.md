**UPDATE — Istruzioni per aggiornamenti e build**

Questo file raccoglie istruzioni rapide per aggiornare le versioni delle dipendenze principali e come creare il pacchetto del progetto.

**Aggiornamento della versione del progetto**

- Aprire il `pom.xml` principale e aggiornare il tag `<version>` alla versione desiderata. Esempio:

```xml
<version>3.8.1</version>
```

Sostituire `3.8.1` con la versione di rilascio che si intende pubblicare.

**Aggiornamento delle dipendenze JasperReports**

Se è necessario aggiornare JasperReports, modificare le dipendenze nel `pom.xml` con la versione desiderata. Esempio con la versione `6.21.5`:

```xml
<dependency>
    <groupId>net.sf.jasperreports</groupId>
    <artifactId>jasperreports</artifactId>
    <version>6.21.5</version>
</dependency>

<dependency>
    <groupId>net.sf.jasperreports</groupId>
    <artifactId>jasperreports-fonts</artifactId>
    <version>6.21.5</version>
</dependency>

<dependency>
    <groupId>net.sf.jasperreports</groupId>
    <artifactId>jasperreports-functions</artifactId>
    <version>6.21.5</version>
</dependency>

<dependency>
    <groupId>net.sf.jasperreports</groupId>
    <artifactId>jasperreports-chart-customizers</artifactId>
    <version>6.21.5</version>
</dependency>

<dependency>
    <groupId>net.sf.jasperreports</groupId>
    <artifactId>jasperreports-chart-themes</artifactId>
    <version>6.21.5</version>
</dependency>

<dependency>
    <groupId>net.sf.jasperreports</groupId>
    <artifactId>jasperreports-metadata</artifactId>
    <version>6.21.5</version>
    <scope>compile</scope>
</dependency>
```

Nota: cambiare `6.21.5` con la versione target desiderata. Dopo aver modificato il `pom.xml`, verificare che non ci siano conflitti di API o di classpath.

**Creazione del pacchetto (ZIP/assembly)**

Per pulire e creare il pacchetto (saltando i test), eseguire:

```bash
mvn -DskipTests clean package
```

Questo comando genera gli artefatti nella directory `target/`. Se il progetto usa un assembly o un plugin per creare un archivio zip, il file risultante sarà normalmente in `target/` o in `target/assembly` (controllare la configurazione di `pom.xml`).