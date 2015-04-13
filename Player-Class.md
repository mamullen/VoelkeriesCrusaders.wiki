# Player.cpp & Player.h
**variables**:
* float speed - The rate at which this particular character will move.
* float rotation - The angle (in degrees) of which way the player is currently facing.
* Matrix34 rotateMx - A matrix used to create rotation matrices that applies the rotation to the forward and right vectors.
* Vector4 position - current position of where the player is
* Vector4 forward - where the player faces
* Vector4 right - the right of the player
* Vector4 up - above the player  
(all forward, right, and up are orthogonal to each other)

**methods**:
* void moveForward() - changes the position of the Player by one step forward
* void moveForward(float speed) - changes the position of the player by one step forward along with a scalar
* void moveBackward();
* void moveLeft();
* void moveRight();
* void rotateLeft() - makes the player rotate its face left
* void rotateRight() - makes the player rotate its face right
* void jump() - boing
* void update() - the method where the player is drawn onto the display
* void print(std::string) - prints information about the player
