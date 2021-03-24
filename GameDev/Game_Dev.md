# Game Dev
## Links
- [[Game_Design]]

## Game Objects

### Positioning

We want to have the positions of the game objects be based on the center of the object. This allows us to have the width and height of the game object be seperate from the image width and height. This will allow for better collision detection.

```rust
struct GameObject {
    width: f32, // full width of the game object
    height: f32, // full height of the game object
    location: Point2<f32>, // center position of the game object in the world
    draw_system: Option<Box<dyn DrawSystem>>
}
```

The draw system for the game object would then take in the game object width, height, and location when it draws. It should know the image that it is going to use and the images width and height. That means that to display the game object image correctly we would need to set the image location thusly.

```rust
let draw_params = DrawParam::new().dest([location.x - image_width / 2.0, location.y - image_height / 2.0])?;
```

### Drawing

We want to draw as fast as possible, put for objects that are moving (aka has a velocity) and our update function is firing at a different rate than the draw function then we will want to have each draw function change the position of the character based on how long its been since the last update function ran. For example, if we have a game object that has the following characteristics

```rust
player.location // Vector2<0.0, 0.0>
player.velocity // Vector2<0.0, 5.0>
```

We know that the next time that we update the player, then the location will be five. But if we have several draw functions before that update happens, then for each of those draws then the player will stay at position 0 until jumping to 5. If our computers can handle the extra draws then we should reward the player with really smooth draws. We can do this by calculating what percentage between updates we are and predict where the player would be.

How we do this is

1. Get the remaining time since we last ran the update function in milliseconds
1. Get the duration between each update function run. For example if we are running updates at 60fps, then it would be 1/60 or 16.667 ms
1. divide the remaining time by the update fps to get the fraction of time we are between updates.
1. Multiply this time by the current known velocity of the game object
1. Add the product to the current location to get the estimated location.
