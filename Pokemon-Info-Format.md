The current version is :
2,Wreckit,Fighting,Steel,50/50/0,None,None,None,Medium_Slow,78,138,112,60,80,50,518,101,"1_Pound,4_Double Kick,8_Rock Throw,15_Bullet Punch,21_Karate Chop,26_Mud Shot,33_Bulldoze,40_Submission,44_Rock Slide"

It does not include evolutions or a descriptions

I'm suggesting moving to full JSON, which would look something like this :

{
  "id": 2,
  "name": "Wreckit",
  "types": ["Fighting","Steel"],
  "description": "Wreckit wrecks it.",
  "Base Exp": 101,
  "Gender":[50,50,0]
  "stats" : {
    "Health": 78,
    "Attack": 138,
    "Defense": 112,
    "Special Attack": 60,
    "Special Defense":80,
    "Speed":50
  },

  "moves": [
    {"1": "Pound"},
    {"4": "Double Kick"},
    {"8": "Rock Throw"},
    {"15": "Bullet Punch"}
  ],

  "evolution":[{
    "id":"42",
    "name":"Fixit",
    "time":"Battle End",
    "triggers":[
        {
          "level":42,
          "type":">="
        },
        {"weather":"sunny"}
      ]
    },{
      "id":"43",
      "name":"Moperton",
      "time":"Battle End",
      "triggers":[
        {
          "level":42,
          "type":">="
        },
        {"weather":"rainy"}
      ]
    }
  ]
}


Feel free to comment