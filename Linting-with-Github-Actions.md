# Ueberblick
Grob zusammengefasst ist Github Actions eine von GitHub bereitgestellte Funktion zur Ausfuehrung bestimmter Aktionen als Reaktion auf bestimmte Ereignisse. Ereignisse oder auch Events koennen beispielsweise ein Pull Request, ein Merge, ein Push und vieles mehr sein.
Als Reaktion auf diese Events kann man dann so genannte Workflows definieren, welche beim Auftreten dieser Events ausgeloest werden sollen.
Diese Workflows bestehen wiederum aus Jobs, welche die einzelnen Aufgaben innerhalb eines Workflows definieren, und werden in dem jeweiligen Repository in dem Verzeichnis '.github/workflows' in .yaml-Format angegeben. Jobs koennen beispielsweise, unter Anderem, das automatische Testen, Bauen, Deployen oder eben auch Linten des Codes durchfuehren.
 
# Ziel
In unserem Fall moechten wir damit folgendes erreichen: Wir mochten den Code, den der User submittet hat, aus dem Kotlin Backend in das neu fuer ihn erstellte Repository pushen. Anschliessend soll in dem Repo ein Workflow getriggert werden, welcher den soeben gepushten Code mithilfe des Megalinters lintet. Sobald der Worklfow in dem Repo durchgelaufen ist, soll dessen Ergebnis (erfolgreich/nicht erfolgreich) wieder im Kotlin Backend landen, wo wir es anschliessend weiter verarbeiten koennen.

# Umsetzung
## Workflow Trigger
Ein naheliegender Ansatz waere es, in dem Repository automatisch einen Workflow zu erstellen, dessen Trigger-Event ein Push in das Repository ist. Das Problem dabei ist nur, dass wir ja den abgegebenen Code des Users mit der Github Api in das Repo pushen und Github es derzeit nicht unterstuetzt, gesamte Ordner mit der REST Api zu pushen. Daher pushen wir jedes File einzeln, wodurch natuerlich auch der Workflow fuer jedes File ausgeloest werden wuerde. Daher waere es besser man push erst alles und Triggert dann den Workflow manuell. Dafuer gibt es ein Trigger-event namens "repository_dispatch":

```
on:
  repository_dispatch:
    types: [test_result]
jobs:
  linting_job: ...
```

Anschliessend kann der Workflow mit folgendem curl getriggert werden:

```
curl -L \
  -X POST \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer <YOUR-TOKEN>" \
  -H "X-GitHub-Api-Version: 2022-11-28" \
  https://api.github.com/repos/OWNER/REPO/dispatches \
  -d '{"event_type":"on-demand-test","client_payload":{"unit":false,"integration":true}}'
```

Dem Request muessen dabei der fuer "YOUR-TOKEN" PAT-Token der Organisation, fuer "OWNER" unseren Organisationsnamen und fuer "REPO" den Namen des Repositorys, also den usernmae, uebergeben werden. 

## Code Linting Job

```
jobs:
  build:
    name: MegaLinter
    runs-on: ubuntu-latest
    permissions:
      issues: write
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          fetch-depth: 0

      - name: MegaLinter
        id: ml
        uses: oxsecurity/megalinter@v7.1.0
        env:
          VALIDATE_ALL_CODEBASE: true
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Ergebnis erhalten
Um das Ergebnis des Linting-Workflows zu erhalten, gibt es verschiedene Moeglichkeiten. Zum Beispiel koennte man mit curl Requests die Logs des Workflow runs auswerten. Oder man koennte den Workflow so konfigurieren, dass er die Informationen in einem Arftifact speichert, welche ebenfalls mit curl Requests erhalten werden koennen. GitHub stellt jedoch auch extra einen Endpoint zur Verfuegung, mit welchem man einige Informationen zu den Workflow Runs erhalten kann, einschliesslich dem Status (erfolgreich/nicht erfolgreich):

```
curl -L \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer <YOUR-TOKEN>" \
  -H "X-GitHub-Api-Version: 2022-11-28" \
  https://api.github.com/repos/OWNER/REPO/actions/runs/RUN_ID
```

Dem Request muessen dabei wieder der PAT-TOKEN aber ausserdem die RUN_ID des Runs mitgegeben werden. Das stellt uns vor die Herausforderung, die richtige RUN_ID des Workflow Runs herauszufinden. Es gibt derzeit keine Moeglichkeit direkt beim Triggern es Workflow beispielsweise die automatisch generierte RUN_ID zu erhalten. Ein einfacher Workaround waere, einfach immer den Status des letzten Workflow Runs abzufragen. Dabei kann es theoretisch zu unangenehmen Edge-Cases kommen, die aber nur unwahrscheinlich auftreten.

Falls nicht nur der Status des Workflows abgefragt werden soll, sondern das gesamte Ergebnis des MegaLinters, kann in dem Workflow ein Job ergaenzt werden, welcher die Reports und Logs des MegaLinters in den Artefakten speichert:

```
name: Archive production artifacts
  if: always()
  uses: actions/upload-artifact@v2
  with:
    name: MegaLinter reports
    path: |
      megalinter-reports
      mega-linter.log
```

Anschliessend koennen diese mit folgendem curl abgefragt werden:

```
curl -L \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer <YOUR-TOKEN>" \
  -H "X-GitHub-Api-Version: 2022-11-28" \
  https://api.github.com/repos/OWNER/REPO/actions/artifacts/ARTIFACT_ID
```

Dabei hat man nun mit der ARTIFACT_ID ein aehnliches Problem wie bei der bereits angesprochenen RUN_ID. Zur Loesung koennte man dafuer aber auch entprechend vorgehen und immer die letzten nehmen.

 
 