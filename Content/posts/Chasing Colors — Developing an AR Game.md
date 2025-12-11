---
date: 2025-12-11 09:28
description: Chasing Colors — Developing an AR Game
tags: Swift, SwiftUI, iOS, Agmented Reality, Game Development
---

# Chasing Colors — Developing an AR Game

After finishing the VisionOS game called Chasing Colors, there was an idea to convert it and enable it to be played on iOS or iPadOS as well. This required usage of ARKit but retaining the game engine from VisionOS game. I wanted to retain as much code as possible and make changes only in the representation module. In order to do this I was using a lot of conditional compilation marks, something like this:

```swift
#if os(visionOS)
    @Environment(\.openImmersiveSpace) private var openImmersiveSpace
    @Environment(\.dismissWindow) private var dismissWindow
#endif
```

This is just a sample from the LevelSelectView.swift file and states that those environment variables will be only available if the game is compiled for VisionOS.
The major change can be seen in the way the game is shown to the user. In the code this looks something like this:

```swift
#if os(visionOS)
    Task { @MainActor in
        if #available(visionOS 1.0, *) {
            _ = await openImmersiveSpace(id: "something")
            dismissWindow()
        }
    }
#else
    // On iOS, push into the game view using NavigationStack
    navPath.append(level)
#endif
```

As you can see, VisionOS only needs ImmersiveSpace to be opened, and the game is already there. Things get a bit complicated in iOS/iPadOS. I am using NavigationPath which is populated with the correct GameView instance for the selected level:

```swift
.navigationDestination(for: GameLevel.self) { level in
#if canImport(SwiftUI)
    // Replace `GameView` with your actual game view if its name differs.
    // It should accept `gameState` and/or `selectedLevel` as needed.
    if let gameView = _GameViewFactory.makeIfAvailable(level: level, selectedLevel: $selectedLevel, gameState: $gameState) {
        gameView
    } else {
        VStack(spacing: 16) {
            Text("Game View not found")
                .font(.headline)
            Text("Selected level: \(String(describing: level).capitalized)")
            Text("Implement a navigation destination to your game view.")
        }
        .padding()
    }
#endif
}
```

This code is using the \_GameViewFactory enum which job is nothing else than returning GameView for the selected level.
GameView brings the substantial addition with ARGameView which is used if the code is compiled for iOS/iPadOS. In addition to that, it will also display an overlay for showing necessary information to the player.
This looks like this:

![AR Game View](/Images/IMG_0961.PNG.png)

# Functioning AR

In order to use AR effectively you need to detect planes where your anchor will reside. In VisionOS it is easier, as the device is on your head, and you always have that as an default anchor. In the AR world, the device cannot be used as an anchor, so you need to detect a plane where you would place the anchor. In my case, I am detecting both horizontal and vertical planes at the begining.
ARViewContainer is UIViewRepresentable and within it contains a Coordinator which is ARSessionDelegate. Plane detection is started automatically once the session is created. Within the session, once the anchor is detected the game is placed. Placing the game is dependent on populating the scene which is specifically created for iOS/iPadOS specific code.

```swift
func populateScene(root: AnchorEntity) {
    // Set the anchor entity for iOS/AR mode
    self.anchorEntity = root

    // Initialize time remaining for this level
    timeRemaining = selectedLevel.timeRemainingPerLevel

    // Clear previous state
    allEntities.forEach { $0.sphere.removeFromParent() }
    allEntities.removeAll()
    currentGame.ballModels.removeAll()

    // Generate colors and positions for AR mode
    let colors = generateRandomColors(selectedLevel: currentLevel)
    let positions = generateNonIntersectingPositions(for: currentLevel.initialObjectsPerLevel + currentSubLevel, isARMode: true)

    for i in 0..<(positions.count) {
        let color = colors.randomElement() ?? .white
        let sphere = createSphere(index: i, position: positions[i], useColor: color)
        let uuid = UUID(uuidString: sphere.name) ?? UUID()
        let ballModel = BallModel(id: uuid, position: sphere.position, pickedUp: false, color: color, sphere: sphere)
        currentGame.ballModels.append(ballModel)
        allEntities.append(ballModel)
        root.addChild(sphere)
    }

    // Choose a target color for text
    let usedColors: [UIColor] = allEntities.reduce([]) { result, ballModel in
        result.contains(ballModel.color) ? result : result + [ballModel.color]
    }
    if let firstColor = usedColors.first {
        print("Setting textColor to: \(firstColor), on thread: \(Thread.isMainThread)")
        // Set textColor on main thread to trigger willSet observer
        DispatchQueue.main.async {
            self.textColor = firstColor
        }
        currentEntities = allEntities.filter { $0.color == firstColor }
    }

    // Start timer for this level
    startTimer()
}
```

As you can see generateRandomColors, generateNonIntersectingPositions and createSphere are methods common for both versions of the game, with added parameter for generateNonIntersectingPositions, isARMode which will determine where the spheres should be positioned, in front of the view point in case isARMode is false or around anchor point if the isARMode true:

```swift
  if isARMode {
      // AR mode: position spheres close to the anchor point
      baseDistance = 0.0 // At the anchor
      spreadRadius = 0.5 // Larger spread for AR placement (50cm) to prevent intersection
  } else {
      // visionOS mode: position spheres in front of user
      baseDistance = 1.0 // 1 meter forward
      spreadRadius = 0.5 // 50cm spread radius around the forward point
  }
```

as well as here:

```swift
if isARMode {
    // AR mode: Generate positions close to anchor
    newPosition = SIMD3<Float>(
        Float.random(in: -spreadRadius...spreadRadius), // Left-right
        Float.random(in: 0.05...spreadRadius), // Above surface
        Float.random(in: -spreadRadius...spreadRadius) // Forward-back
    )
} else {
    // visionOS mode: Generate random position in a hemisphere in front of user
    newPosition = SIMD3<Float>(
        Float.random(in: -spreadRadius...spreadRadius), // Left-right
        Float.random(in: -spreadRadius/2...spreadRadius), // Slightly up-biased
        -baseDistance + Float.random(in: -0.4...0.4) // 1m forward ± 20cm
    )
}
```

The game play is simple, you need to tap on the sphere to pop it and then it is determined was it the correct color or not. The function that does this is here:

```swift
func handleEntityTap(at location: CGPoint, in arView: ARView) {
    // Perform entity hit test
    let results = arView.hitTest(location)

    guard let firstResult = results.first else { return }
    let entity = firstResult.entity

    // Check if entity has collision component (all game spheres should)
    guard entity.components.has(CollisionComponent.self) else { return }

    // Check if this is actually a game sphere (not instruction text)
    guard entity.name.contains("-") else { return }

    // Prevent double-tapping by disabling collision immediately
    entity.components.remove(CollisionComponent.self)

    // Get color before handling tap
    let color = gameState.getColorOfEntity(entity)

    // Play sound
    playBalloonPopSound()

    // Create explosion effect at current position
    createExplosionEffect(at: entity, with: color, in: arView)

    // Temporarily store entity reference and remove it from parent to prevent GameState from finding it
    let entityParent = entity.parent
    let entityPosition = entity.position
    entity.removeFromParent()

    // Re-add entity to parent so we can animate it
    entityParent?.addChild(entity)
    entity.position = entityPosition

    // Update game state logic (score, level progression) but entity is already removed from GameState's tracking
    updateGameStateLogic(for: entity)

    // Animate the sphere shrinking and then remove it manually
    animateSphereDissapear(entity: entity) { [weak self] in
        DispatchQueue.main.async {
            // Manually remove the entity after animation
            entity.removeFromParent()
        }
    }
}
```

Of course there could be further optimization of code usage and more of the code from the original version of the game could be used within the AR game, but that is something for future versions of the game. As it is now, this represents a solid base for several other games that I have in my queue, like scrabble type of game also for AR and VisionOS, customized for different languages.
