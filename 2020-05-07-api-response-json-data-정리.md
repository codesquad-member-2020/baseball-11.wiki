
#### 게임 선택 화면
```Javascript
teamData = [
    {
        id: 1,
        away: {
            teamName: '키움',
            player: null,
        },
        home: {
            teamName: '롯데',
            player: null,
        },
    },
    {
        id: 2,
        away: {
            teamName: 'LG',
            player: null,
        },
        home: {
            teamName: '두산',
            player: null,
        },
    },
    {
        id: 3,
        away: {
            teamName: '한화',
            player: null,
        },
        home: {
            teamName: '삼성',
            player: null,
        },
    },
    {
        id: 4,
        away: {
            teamName: 'LA 다저스',
            player: null,
        },
        home: {
            teamName: '맨유',
            player: null,
        },
    },
    {
        id: 5,
        away: {
            teamName: '레알마드리드',
            player: null,
        },
        home: {
            teamName: '토트넘',
            player: null,
        },
    },
];
```

#### 게임 진행 로그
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

#### 볼 카운트
```Javascript
ballCount = [{
    strike: 2,
    ball: 3,
    out: 2
}]

// 잔루 상황
baseCount = [{
    base: 3
}]

// 공수 상태
chance = [{
    inning: 2,
    top_bottom: "top",
    chance: "수비"
}]
```

#### 점수판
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

#### 상세 선수 명단
```Javascript
playerList = [{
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
        totalshit: 4,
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
        totalshit: 4,
        totalsOut: 5
    },
}]
```