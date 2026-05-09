# Overview
This project uses a simple event-driven architecture in Unity to communicate between scripts.
The PlayerMouvement script fires an event whenever the player moves, and the ProgressBarManager listens to that event to update the UI progress bar.
This approach keeps scripts decoupled, reusable, and easier to maintain.

# Event Flow
Player Moves  
      ↓  
PlayerMouvement fires event  
      ↓  
ProgressBarManager receives event  
      ↓  
Progress bar updates  

# Firing Events
## PlayerMouvement.cs
The player movement script detects movement by comparing the current player position with the previous position.
When movement is detected:
The player's current Y position is sent through an event
Other scripts can subscribe and react to it

1. **Event Declaration**  
`public static event Action<float> OnPlayerMouvement;`

2. **Explanation**
* Action<float> means the event sends a float parameter
* In this case, the parameter is the player's Y position
* static allows other scripts to access the event globally

3. **Firing the Event**  
`OnPlayerMouvement?.Invoke(lastPlayerPosition.y);`

4. Explanation  
* Invoke() fires the event
* ?. safely checks if there are subscribers before invoking
* lastPlayerPosition.y is sent to listeners

# Receiving Events
## ProgressBarManager.cs

The ProgressBarManager subscribes to the movement event and updates the progress bar whenever the event is triggered.

1. **Subscribing to the Event**  
`private void OnEnable()`
`{`
    `PlayerMouvement.OnPlayerMouvement += UpdateProgressBar;`
`}`
2. **Explanation**  
* += subscribes to the event
* UpdateProgressBar becomes the listener method
* Every time the event fires, this method executes

3. **Receiving Event Data**  
`private void UpdateProgressBar(float playerY)`
`{`
    `if(playerY < finishLine.position.y)`
        `slider.value = 1 - (MathF.Abs(finishLine.position.y - playerY) / distance);`
`}`
4. **Explanation**
* playerY is received from the event
* The progress bar value is calculated based on player progression
* The slider updates dynamically

# Unsubscribing from the Event  
`private void OnDisable()`
`{`
    `PlayerMouvement.OnPlayerMouvement -= UpdateProgressBar;`
`}`
## Why This Is Important  

Always unsubscribe from events to avoid:

* Memory leaks
* Null reference issues
* Multiple subscriptions
* Unexpected behavior
