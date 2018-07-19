# InputAdapter
The `InputAdapter` handles mouse and keyboard listeners. Let's start with getting keyboard input.

```java
DefaultKeyListener listener = myGameManagerInstance.getInputAdapter().getKeyboard();
```

# Keyboard listener
Now that you have the keyboard listener instance you can check which keys are down and for how long.

```java
boolean keyPressedW = listener.isKeyDown(KeyEvent.VK_W);
```

To check how long a key has been down:
PS. This value is in milliseconds.

```java
long timeW = listener.keyDownDuration(KeyEvent.VK_W);
```

# Mouse listener
To get an instance of the mouse listener:

```java
DefaultMouseListener listener = myGameManagerInstance.getInputAdapter().getMouse();
```

The mouse listener contains these methods.

`Point getLastClick()`, `boolean isMouseDown()`, `Component getEnteredComponent()`.

`getEnteredComponent()` WILL return null if no component was entered.

# Registering custom adapters and listeners

Want to register a custom listener or adapter? The InputAdapter contains methods for just this.

To register a custom keyboard listener:

```java
inputAdapter.addKeyListener(new MyKeyListener());
```

Removing adapters or listeners:

```java
inputAdapter.removeKeyListener(keyListenerInstance);
```

```java
inputAdapter.removeMouseListener(mouseListenerInstance);
```

```java
inputAdapter.removeMouseAdapter(mouseAdapterInstance);
```


To register a custom mouse listener:

```java
inputAdapter.addMouseListener(new MyMouseListener());
```

You can also register custom adapters.

```java
inputAdapter.addMouseAdapter(new MyMouseAdapter());
```