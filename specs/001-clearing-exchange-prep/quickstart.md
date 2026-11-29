# Quickstart

This describes how the service is run once it is built. Nothing here works yet.

## Prerequisites

Java 21 or later, Maven, the Akka CLI, and a configured Akka repository token.

## Build and test

```shell
mvn verify
```

## Run locally

```shell
mvn compile exec:java
```

The service listens on `http://localhost:9000`. The screen is at `/ui/`.

## A development token

Dev mode and tests accept unsigned tokens. A deployed service does not.

```shell
token() {
  local h p
  h=$(printf '{"alg":"none"}' | base64 | tr -d '=\n' | tr '/+' '_-')
  p=$(printf '{"iss":"clearing-dev","sub":"%s","role":"%s"}' "$1" "$2" | base64 | tr -d '=\n' | tr '/+' '_-')
  printf '%s.%s.' "$h" "$p"
}
```

## Walk through (synthetic data only)

1. As a rule administrator, load members, routing with each receiver's paper or image setting,
   and the calendar.

   ```shell
   curl -X PUT localhost:9000/reference/members \
     -H "Authorization: Bearer $(token admin-1 rule-administrator)" \
     -H 'Content-Type: application/json' \
     -d '{"members":["901","902"],"exceptions":[]}'
   ```

2. Make a synthetic X9 file. The generator will be a test utility.

   ```shell
   mvn -q test-compile exec:java -Dexec.classpathScope=test \
     -Dexec.mainClass=com.example.SyntheticX9Files -Dexec.args="target/synthetic.x9"
   ```

3. Send it as the capture system.

   ```shell
   curl -X POST localhost:9000/files \
     -H "Authorization: Bearer $(token capture-1 capture-system)" \
     -H 'Content-Type: application/octet-stream' \
     --data-binary @target/synthetic.x9
   ```

   Expect 202 with a fileId. Send it again and expect "already received".

4. List the items. Open one and see its file, cash letter, batch, method and reasons.
5. As a rule administrator, set a cut-off a few minutes ahead in the calendar, then see the
   bundle close.
6. Report it exchanged as the sending system. Reopening it is then refused.
7. Send the synthetic file with a wrong batch total. Expect a rejection and no new items.

Institution numbers here are made up.
