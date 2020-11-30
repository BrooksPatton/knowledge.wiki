# Game Dev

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
