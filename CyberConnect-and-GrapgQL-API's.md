### Follow/UnFollow 

### Request: 
ethereumAddress: String

### Response: 

event(success/failure)

## Getting an Address identity
 
It includes user Follower, Following and friends List. Please Note that these lists support pagination(In case you need it)

### Request: 
ethereumAddress: String

NumberOfFirstFollowers: Int (optional)

NumberOfFirstFollowings: Int (optional)

NumberOfFirstFriends: Int (optional)


### Response(Example):
```{
  "data": {
    "identity": {
      "address": "0x8ddd03b89116ba89e28ef703fe037ff77451e38e",
      "domain": "zhimao.eth",
      "ens": "zhimao.eth",
      "social": {
        "twitter": ""
      },
      "avatar": "https://lh3.googleusercontent.com/qsxnWQWDdIUW67jNYMSmVIbDQri367mRucU7dELJTG0hGBgy11UoaSYLAixy7vnuUqJhg7yhgW5fybts2gmcJd5dQcA7MYgXjRF0Qw=s128",
      "joinTime": "2021-06-15T23:05:20Z",
      "followerCount": 2431,
      "followingCount": 62,
      "followers": {
        "pageInfo": {
          "startCursor": "0",
          "endCursor": "2",
          "hasNextPage": true,
          "hasPreviousPage": false
        },
        "list": [
          {
            "address": "0x002556d2ff1766dc2dcfe95c3066745c0eb2d885",
            "domain": "iamgood.eth",
            "ens": "iamgood.eth",
            "avatar": "",
            "alias": "",
            "namespace": "CyberConnect",
            "lastModifiedTime": "2021-12-20T13:08:23Z"
          },
          {
            "address": "0x0029566ff9fea60fb57c8f27bf631384fef2bccf",
            "domain": "",
            "ens": "",
            "avatar": "",
            "alias": "",
            "namespace": "CyberConnect",
            "lastModifiedTime": "2021-12-14T15:45:33Z"
          },
          {
            "address": "0x00308e305251a726477ee87d6d2f13911c883f88",
            "domain": "",
            "ens": "",
            "avatar": "",
            "alias": "",
            "namespace": "CyberConnect",
            "lastModifiedTime": "2021-12-14T04:56:25Z"
          }
        ]
      },
      "followings": {
        "pageInfo": {
          "startCursor": "0",
          "endCursor": "2",
          "hasNextPage": true,
          "hasPreviousPage": false
        },
        "list": [
          {
            "address": "0x01eacadf51ff60916157e32a58f640fe854e530f",
            "domain": "kayci.eth",
            "ens": "kayci.eth",
            "avatar": "",
            "alias": "",
            "namespace": "CyberChat",
            "lastModifiedTime": "2021-11-18T01:56:24Z"
          },
          {
            "address": "0x03027d7312e7fb96447067ab5590de0ca1c4bf62",
            "domain": "showmenft.eth",
            "ens": "showmenft.eth",
            "avatar": "https://lh3.googleusercontent.com/moxjkj_FdHZ0tY_Q6ylPKPEj_b8TxjgKgW6x6hzR_6eR2hZQQOvx4uzvgFKosNCTBUCzeloNCqLNGY8I0QZTHHkDAo6c1nJ0T1rj=s128",
            "alias": "",
            "namespace": "CyberConnect",
            "lastModifiedTime": "2021-12-18T09:59:26Z"
          },
          {
            "address": "0x04048239f7c525989022e0dc7f988565dedcd1e4",
            "domain": "",
            "ens": "",
            "avatar": "",
            "alias": "",
            "namespace": "CyberChat",
            "lastModifiedTime": "2021-11-18T01:56:17Z"
          }
        ]
      },
      "friends": {
        "pageInfo": {
          "startCursor": "0",
          "endCursor": "2",
          "hasNextPage": true,
          "hasPreviousPage": false
        },
        "list": [
          {
            "address": "0x0724b23bf45d7cb81c128681ec17d2e98eb9b0f2",
            "domain": "yoyojin.eth",
            "ens": "yoyojin.eth",
            "avatar": "https://lh3.googleusercontent.com/uGXAYLgM5B6fSAsLKD6vp4KTQbjdN5OXbpzssVk_ZYO8qf24a3OrJsD3qxppbyq5VTt7r0U7V2J3X5nAe44M6Gy_bu-QITgSKDAT=s128",
            "alias": "",
            "namespace": "CyberConnect",
            "lastModifiedTime": "2021-12-24T02:26:04Z"
          },
          {
            "address": "0x0aa5973f2614dccfbe53c8273da22502d7e4fbd5",
            "domain": "1pay.eth",
            "ens": "1pay.eth",
            "avatar": "https://lh3.googleusercontent.com/ErzzE3yOWC6hP4YJTxfSuonFJtXwJBXXmLQNYXx0AGf7u9EvX0hqMssnvZekKOlg8tBJs1zqTAdcn6JWI2D0zomPtNqzQOM4Mw9e=s128",
            "alias": "",
            "namespace": "CyberConnect",
            "lastModifiedTime": "2021-12-18T10:05:51Z"
          },
          {
            "address": "0x115df6f4f46c6dc5118717ebc5d94197182bd1b4",
            "domain": "xibeijia.eth",
            "ens": "xibeijia.eth",
            "avatar": "",
            "alias": "",
            "namespace": "CyberChat",
            "lastModifiedTime": "2021-12-02T07:51:38Z"
          }
        ]
      }
    }
  }
}
```

## Recommended Following List

### Request: 
ethereumAddress: String

NumberOfFirstRecommendations: Int (optional)

filter: RecommFilter (optional)
```
enum RecommFilter {
SOCIAL
NFT
DEFI
GAME
}
```


### Response(Example):

```
{
  "data": {
    "recommendations": {
      "result": "SUCCESS",
      "data": {
        "pageInfo": {
          "startCursor": "0",
          "endCursor": "2",
          "hasNextPage": true,
          "hasPreviousPage": false
        },
        "list": [
          {
            "address": "0x33e536e1b620f21a6dc02e00a0f6ef7df778a547",
            "domain": "dilan.eth",
            "ens": "dilan.eth",
            "avatar": "",
            "recommendationReason": "wearehiring.eth also followed them",
            "followerCount": 16
          },
          {
            "address": "0xf0d6999725115e3ead3d927eb3329d63afaec09b",
            "domain": "gmoney.eth",
            "ens": "gmoney.eth",
            "avatar": "",
            "recommendationReason": "wearehiring.eth also followed them",
            "followerCount": 20
          },
          {
            "address": "0x78405afb7a6e124bcd52aa07e1e31c7f1812521d",
            "domain": "msv.eth",
            "ens": "msv.eth",
            "avatar": "",
            "recommendationReason": "wearehiring.eth also followed them",
            "followerCount": 24
          }
        ]
      }
    }
  }
}
```

## Homepage

### Request:

network: String

### Response:
```
{
  "data": {
    "homePage": {
      "userCount": 400051,
      "connectionCount": 21245386
    }
  }
}
```

## Proof

### Request:

fromAddress: String

toAddress: String

### Response:
```
{
  "data": {
    "proof": ""
  }
}
```

## FollowStatus

### Request:

fromAddress: String

toAddress: String

### Response:
```
{
  "data": {
    "followStatus": {
      "isFollowed": true,
      "isFollowing": true
    }
  }
}
```

## FollowingAlias

### Request:

fromAddress: String

toAddress: String

### Response:
```
{
  "data": {
    "followingAlias": ""
  }
}
```

## Popular

### Request:

fromAddress: String (optional)

numberOfFirstPopular: Int (optional)

tags: List(Tag)
```
enum Tag {
PLAZA
FEATURED
NFTMARKET
}
```

### Response:
```
{
  "data": {
    "popular": {
      "pageInfo": {
        "startCursor": "0",
        "endCursor": "1",
        "hasNextPage": true,
        "hasPreviousPage": false
      },
      "list": [
        {
          "address": "0x148d59faf10b52063071eddf4aaf63a395f2d41c",
          "domain": "cyberlab.eth",
          "ens": "",
          "recommendationReason": "CyberConnectHQ",
          "followerCount": 13127,
          "isFollowing": true,
          "avatar": "https://images.cybertino.io/cyberconnect_logo"
        },
        {
          "address": "0xd8da6bf26964af9d7eed9e03e53415d37aa96045",
          "domain": "vitalik.eth",
          "ens": "",
          "recommendationReason": "Ethereum Founder Vitalik Buterin",
          "followerCount": 10436,
          "isFollowing": true,
          "avatar": "https://lh3.googleusercontent.com/GSQxz8zAPM93ECC9DKknywfFp0JALYzSsixun1eaKDn56_Or1omalzZ9KgzmWi0uZBCSd5XJ7jMnOxsUCR7ZpHPgzjelSiB-TayaA8E=s128"
        }
      ]
    }
  }
}
```

## Featured

### Request:

fromAddress: String (optinal)

### Response:
```
{
  "data": {
    "featured": [
      {
        "address": "0xabc7eba2d69ebe231441bbebb3489eef3b6ae4e9",
        "domain": "nikkor.eth",
        "ens": "",
        "recommendationReason": "Chinese Crypto KOL",
        "followerCount": 230,
        "isFollowing": false,
        "avatar": "https://lh3.googleusercontent.com/kb09QVdtfAsJ6vaEHfEzw4aaWvrZlAMnovyI6YDpIqAB_gqOVd6gm8S-_6pI2RgNOCB2-D0Ki3T1ilnjen7gpnfk9zWb5xkTT-U9PA=s128"
      },
      {
        "address": "0x6e5cd14de0ad04f4012d057acdb01109a8f7b676",
        "domain": "",
        "ens": "",
        "recommendationReason": "Sismo",
        "followerCount": 208,
        "isFollowing": false,
        "avatar": ""
      },
      {
        "address": "0x03027d7312e7fb96447067ab5590de0ca1c4bf62",
        "domain": "showmenft.eth",
        "ens": "",
        "recommendationReason": "Show Me",
        "followerCount": 1682,
        "isFollowing": true,
        "avatar": "https://lh3.googleusercontent.com/moxjkj_FdHZ0tY_Q6ylPKPEj_b8TxjgKgW6x6hzR_6eR2hZQQOvx4uzvgFKosNCTBUCzeloNCqLNGY8I0QZTHHkDAo6c1nJ0T1rj=s128"
      },
      {
        "address": "0xef8305e140ac520225daf050e2f71d5fbcc543e7",
        "domain": "fabien.eth",
        "ens": "",
        "recommendationReason": "Founder of Snapshot",
        "followerCount": 2668,
        "isFollowing": true,
        "avatar": "https://lh3.googleusercontent.com/R7iNrAYD7iNs1U7uo0mgZ_WPeGpZE2NFv6B7Byjw6lWDogpqRf7TGqsXUbKuujbuXdAeM6C6JAsWItUX6k9smfIZtFWnmFkH7v7j2u0=s128"
      },
      {
        "address": "0x2333a0627873ed9e705934b820c01d6193ab2a67",
        "domain": "harryz.eth",
        "ens": "",
        "recommendationReason": "Co-Founder of Project Galaxy",
        "followerCount": 482,
        "isFollowing": false,
        "avatar": "https://lh3.googleusercontent.com/80ikmjSvWM77r0AAkgdWZjy-Ps4uq3HCexjAhy8nt3LJJV3mlWOTIFpGc9L8VoyuDKXe5JVYWLROKc3AJNDIAALNHQhlcqtLXh4kldo=s128"
      },
      {
        "address": "0xa9b36da931a19a7619b6bd5835a3765dccd7c298",
        "domain": "bmer19.eth",
        "ens": "",
        "recommendationReason": "Co-Founder of Odaily",
        "followerCount": 359,
        "isFollowing": false,
        "avatar": "https://lh3.googleusercontent.com/ZKHGKoG6QjRBoR97gDN4vav3ABc2HXBWFc2jA02fBARUfJZ9JGWUr2CuYccCSVOpSmc1Zvk85RoH0iWYNxiC_RLQe469-gqhpNA1Qw=s128"
      },
      {
        "address": "0x7323b13669028780c6450a620064e30654a5be2c",
        "domain": "",
        "ens": "",
        "recommendationReason": "Impossible Finance",
        "followerCount": 152,
        "isFollowing": true,
        "avatar": ""
      },
      {
        "address": "0x7853eabb6cfa980ebfd27e3f77e69590ea53c0b7",
        "domain": "bspeak.eth",
        "ens": "",
        "recommendationReason": "Japanese Crypto Writer",
        "followerCount": 1582,
        "isFollowing": true,
        "avatar": "https://cdn-ak.f.st-hatena.com/images/fotolife/C/CoffeeTimes/20211214/20211214163720.png"
      },
      {
        "address": "0x07268d7b3e591d2ed547840aeba16d4b70e77777",
        "domain": "wayn.eth",
        "ens": "",
        "recommendationReason": "Co-Founder of Project Galaxy",
        "followerCount": 480,
        "isFollowing": false,
        "avatar": "https://pbs.twimg.com/profile_images/1450994920915759105/Zww-ZbXz_400x400.jpg"
      }
    ]
  }
}
```

## Rankings

### Request:

fromAddress: String (optinal)

numberOfFirstRankings: Int

### Response:
```
{
  "data": {
    "rankings": {
      "result": "",
      "data": {
        "pageInfo": {
          "startCursor": "0",
          "endCursor": "1",
          "hasNextPage": true,
          "hasPreviousPage": false
        },
        "list": [
          {
            "address": "0x148d59faf10b52063071eddf4aaf63a395f2d41c",
            "domain": "cyberlab.eth",
            "ens": "cyberlab.eth",
            "followerCount": 12261,
            "isP10": true,
            "isFollowing": true,
            "avatar": ""
          },
          {
            "address": "0xebed0bf2701e905b4c576b3dc943d797bac226ed",
            "domain": "pisofa.eth",
            "ens": "pisofa.eth",
            "followerCount": 10043,
            "isP10": false,
            "isFollowing": true,
            "avatar": ""
          }
        ]
      }
    }
  }
}
```

## GetActivationCode

### Request:

address: String

### Response:
```
{
  "data": {
    "activationCode": {
      "result": "SUCCESS",
      "code": "10024970"
    }
  }
}

```

### Resources

* [https://docs.cyberconnect.me/](https://docs.cyberconnect.me/)