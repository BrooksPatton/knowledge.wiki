# GGEZ

## Images

### Loading

Images need to be in a `resources` folder in the same directory as the executable. For easier development we can create a symbolic link to the resources directory in each of the target folders.

Open a `Command Prompt as an administrator` then run this command

```
c:\Users\scgry\Documents\code\brooks_builds\jungle\target\debug>mklink /D resources ..\..\resources

symbolic link created for resources <<===>> ..\..\resources

c:\Users\scgry\Documents\code\brooks_builds\jungle\target\debug>
```

### Rotating

If we have a spritesheet and want to rotate the image, we can do so with a scale and offset like. Scaling with a -1.0 will not change the size of the image, but rather flip on the axis that is being scaled on. After we scale by a negative, we need to fix the positioning using the offset, which should be the same value of the scale.

```rust
DrawParam::new()
    .dest([location.x, location.y])
    .src(Rect::new(0.0, 0.0, 1.0 / 5.0, 1.0))
    .offset(Point2::new(1.0, 0.0))
    .scale([-1.0, 1.0]),
```
