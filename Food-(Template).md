```yaml
    date: 12-13-2014
    type: food
    title: Food
    texture: food.png
    shape: food.shape
    coordinates:
        - 0 0 16 16
        - 16 16 32 32
    creative-tab-name: food
    show-in-creative-tab: true
    consumption:    
        food-change: 1
        saturation-change: 1
        health-change: 1
        wolf-favorite: false
        always-edible: true
    fuel:
        enabled: true
        max-burn-time: 100 
    recipes:
        0:
            type: shaped
            amount: 2
            data: 0
            ingredients:
                - air air air
                - air stone air
                - air sand air
        1:
            type: shapeless
            amount: 2
            data: 0
            ingredients:
                - air stone air
                - air sand air
        2:
            type: smelt
            input: sand
            amount: 2
            data: 0
            experience: 10
```