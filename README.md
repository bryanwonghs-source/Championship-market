name: Championship market
on:
  workflow_dispatch:
  push:
    branches: [main]
  schedule:
    - cron: '2-59/5 * * * *'
permissions:
  id-token: write
concurrency:
  group: championship
  cancel-in-progress: false
jobs:
  update:
    if: github.repository == 'bryanwonghs-source/Championship-market' && github.event.repository.private == false
    runs-on: ubuntu-latest
    timeout-minutes: 4
    steps:
      - name: Update league data
        env:
          HOST: https://championship-market.airplay-music-18d3.workers.dev
        run: |
          set -euo pipefail
          token=$(curl -fsS -H "Authorization: Bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=championship-market-sync" | jq -er .value)
          echo "::add-mask::$token"
          curl -fsS -H "Authorization: Bearer $token" "$HOST/publish/seed" -o seed.gz
          echo 'e3decf7b656c7908f38c7df7593b728103783ac497de7e68de7450f052650b06  seed.gz' | sha256sum -c
          status=$(curl -sS -H "Authorization: Bearer $token" "$HOST/publish/checkpoint" -o checkpoint.gz -w '%{http_code}')
          mkdir cache cloud research
          restore() { gzip -dc "$1" | node -e 'const fs=require("fs");for(const [file,body] of Object.entries(JSON.parse(fs.readFileSync(0)))){if(!/^(cache\/|cloud\/)?[a-zA-Z0-9_-]+\.(mjs|js|json|html|css)$/.test(file))throw Error(file);fs.writeFileSync(file,body)}'; }
          restore seed.gz
          if [[ "$status" == 200 ]]; then restore checkpoint.gz; elif [[ "$status" != 404 ]]; then exit 1; fi
          node refresh.mjs
          MARKET_KEY="$token" node cloud/publish.mjs
