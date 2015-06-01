```cpp
#include "MitchGame.h"

using namespace ma;

int main() {
	// Create an instance of your game.
	MitchGame* game = new MitchGame();
	game->Start();
	return 0;
}
```

```cpp
#include "MitchGame.h"
#include "Sprite.h"
#include "Transform.h"
#include "Entity.h"

using namespace ma;

Transform* TransformComponent;

MitchGame::MitchGame() : Game() {
}

MitchGame::~MitchGame() {
	Game::~Game();
}

void MitchGame::Initialize() {
  	// Create an entity.
  	Entity& TestEntity = GameWorld->CreateEntity();

  	// Add some components
  	Transform& TransformComponent = TestEntity.AddComponent<Transform>();
  	Sprite& SpriteComponent = TestEntity.AddComponent<Sprite>();

   	// Start changing some values
   	TransformComponent.Position = glm::vec2(1.f, 0.5f);
   	SpriteComponent.SetSourceImage("Default.png");

  	// Tell the world the entity is ready to be updated
  	TestEntity.SetActive(true);
}

void MitchGame::Update(float DeltaTime) {
	TransformComponent->Position += glm::vec3(10 * DeltaTime, 10 * DeltaTime, 0);
}

void MitchGame::End() {
	
}
```
