## 챔피언 정보
get - http://ddragon.leagueoflegends.com/cdn/10.1.1/data/ko_KR/champion.json

## 유저 정보
get - https://kr.api.riotgames.com/lol/summoner/v4/summoners/by-name/${name}?api_key=${apiKey}

### response
```
{
    "id": "dq5InHrNmJr0ki0nnNAYGoUUYr-ejBCLW6VB00ueDEDhq9s",
    "accountId": "qgWAHWtQSdog7dEc9i-Z7efmfuECeXUt6JLGfq-zZxjP",
    "puuid": "h_HF1RHPWukRzP-u1BB62f0kfexyKfK5HhRyBrHWABKCqx6cw85q_cDsFh2fgGtWL68db7ZYJIH0wQ",
    "name": "Newtone",
    "profileIconId": 3367,
    "revisionDate": 1602818340000,
    "summonerLevel": 97
}
```

## 최근 매치 정보
get - https://kr.api.riotgames.com/lol/match/v4/matchlists/by-account/${유저정보_accountId}?api_key=${apiKey}

### params
champion=142(챔피언 정보 - 조이 Key값)<br />
beginIndex=1<br />
endIndex=2<br />

### response

```
{
    "matches": [
        {
            "platformId": "KR",
            "gameId": 4721040400,
            "champion": 142,
            "queue": 420,
            "season": 13,
            "timestamp": 1602842225245,
            "role": "DUO_SUPPORT",
            "lane": "BOTTOM"
        }
    ],
    "startIndex": 0,
    "endIndex": 1,
    "totalGames": 128
}
```
https://kr.api.riotgames.com/lol/match/v4/matchlists/by-account/qgWAHWtQSdog7dEc9i-Z7efmfuECeXUt6JLGfq-zZxjP?endIndex=2&beginIndex=1&api_key=RGAPI-22971e22-fd9b-471f-90ee-03645f1b1c7b