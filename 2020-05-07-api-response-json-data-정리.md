## 게임 선택 화면

### Github-OAuth

- 링크 : https://github.com/login/oauth/authorize/?client_id=4946b46078dcaa5adfa6&scope=user

링크타고 성공하면 github 아이디 반환 + 쿠키에 jwt 넣어서 보냄

```json
'github-id'
```


<br>

### 팀 조회

- GET api/teams

```Javascript
teamData = [
    {
        gameNumber: 1,
        away: {
            id : 1,
            teamName: '키움',
            player: null,
        },
        home: {
            id : 2,
            teamName: '롯데',
            player: null,
        },
    },
    {
        gameNumber: 2,
        away: {
            id : 3,
            teamName: 'LG',
            player: null,
        },
        home: {
            id : 4,
            teamName: '두산',
            player: null,
        },
    },
    {
        gameNumber: 3,
        away: {
            id : 5
            teamName: '한화',
            player: null,
        },
        home: {
            id : 6
            teamName: '삼성',
            player: null,
        },
    },
];
```

<br>


### 팀 선택

- POST /api/teams/{id}
- 유저가 없어서 선택 성공시

```json
true
```

- 유저가 이미 있어서 선택 실패시 (만들고 있음)

```
false
```

<br>



### 팀 대기

- POST /api/games/{id}

- 유저대기시

```
false
```

- 유저 매칭 성공

```
true
```

<br/>



### 게임 진행 로그

```Javascript
log = [
    {
        number: 7,
        name: '류현진',
        log: [
            {
                id: 1,
                status: '스트라이크',
                strike: 1,
                ball: 0
            },
            {
                id: 2,
                status: '스트라이크',
                strike: 2,
                ball: 0
            }
        ],
        result: null
    },
    {
        number: 6,
        name: '이용대',
        log: [
            {
                id: 1,
                status: '스트라이크',
            },
            {
                id: 2,
                status: '스트라이크',
            },
        ],
        result: '안타'
    }
]
```

<br>

### 볼 카운트

```Json
{
  "gamedata": { 
	"ballCount" : {
    	    "strike": 2,
    	    "ball": 3,
    	    "out": 2
	},
	"baseCount" : 3,
	"game" : {
    	    "inning" : 2,
    	    "topBottom": "top",
    	    "position": "수비"
	}
    }
}
```

| 키        | 값                                      |
| --------- | --------------------------------------- |
| gamedata  | 게임 데이터                             |
| ballCount | 볼카운트 (strike, ball, out)            |
| baseCount | 주루 (1루 2루 3루) : 주루는 숫자로 표현 |
| game      | 팀의 공격, 수비 표시                    |
| topBottom | "top"(초), "bottom"(말)                 |


<br>

### 점수판

```Javascript
scoreBoard = [{
    away: {
        teamName: 'LA 다저스',
        player: 'Sunny',
        score: 1
    },
    home: {
        teamName: '맨유',
        player: 'taek',
        score: 5
    },
}]
```

#### 현재 투수, 타자 정보

```Javascript
currentPlayer = [{
    pitcher: {
        name: 'choi',
        pitchNumber: 39,
    },
    hitter: {
        name: 'ryu',
        batterBox: 1,
        hit: 0
    }
}]
```

#### 상세 점수판

```Javascript
detailScore = [{
    away: {
        teamName: 'LA 다저스',
        player: 'Sunny',
        board: [
            {
                inning: 1,
                scoring: 1
            },
            {
                inning: 2,
                scoring: 0
            },
            {
                inning: 3,
                scoring: 0
            },
            {
                inning: 4,
                scoring: 0
            }
        ],
        totalScore: 1
    },

    home: {
        teamName: 'Marvel',
        player: 'Sunny',
        board: [
            {
                inning: 1,
                scoring: 1
            },
            {
                inning: 2,
                scoring: 2
            },
            {
                inning: 3,
                scoring: 2
            },

        ],
        totalScore: 5
    },
}]
```



### 상세 선수 명단

- GET /api/games/{id}/players 

```
{
	playerList : [{
    	away: {
        	teamName: 'Cap',
        	teamInfo: [
            	{
                	battingOrder: 1,
                	name: 'kim',
                	batterBox: 1,
                	hit: 1,
                	out: 0,
                	average: 0.333

            	},
            	{
                	battingOrder: 2,
                	name: 'Lee',
                	batterBox: 1,
                	hit: 1,
                	out: 0,
                	average: 0.333

            	}
        	],
        	totalsBatterBox: 9,
        	totalsHit: 4,
        	totalsOut: 5
    	},

    	home: {
        	teamName: 'Marvel',
        	teamInfo: [
            	{
                	battingOrder: 1,
                	name: 'kim',
                	batterBox: 1,
                	hit: 1,
                	out: 0,
                	average: 0.333

            	},
            	{
                	battingOrder: 2,
                	name: 'Lee',
                	batterBox: 1,
                	hit: 1,
                	out: 0,
                	average: 0.333

            	}
        	],
        	totalsBatterBox: 9,
        	totalsHit: 4,
        	totalsOut: 5
    	},
	}]
}
```