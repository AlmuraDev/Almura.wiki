```yaml
    date: 12-13-2014
    type: item
    title: Item
    texture: item.png
    shape: item.shape
    coordinates:
        - 0 0 16 16
        - 16 16 32 32
    fuel:
        enabled: true
        max-burn-time: 100
    creative-tab-name: item
    show-in-creative-tab: true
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
            amount: 2
            data: 0
            input: sand
            experience: 10
```