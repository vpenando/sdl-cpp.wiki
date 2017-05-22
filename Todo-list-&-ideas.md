## Todo list

### I. More generic `sdl::EventHandler::on`
```cpp
namespace events {
  using EventType = int;
  constexpr EventType Quit = -1;

  namespace mouse {
    // Todo: Use the existing enum 'ClicCode'?
    // => using Click = sdl::ClickCode
    enum Click : EventType {
      Left   = SDL_BUTTON(SDL_BUTTON_LEFT),  //!< The left click
      Right  = SDL_BUTTON(SDL_BUTTON_RIGHT), //!< The right click
      Middle = SDL_BUTTON(SDL_BUTTON_MIDDLE) //!< The middle click
    };
  } // namespace events::mouse

  namespace keyboard {
    // Todo: Use the existing enum 'KeyCode '?
    // => using Press = sdl::KeyCode 
    enum Press : EventType {
      A,
      // ...
    };
  } // namespace events::keyboard
} // namespace events

class Handler {
public:
  template<events::EventType event>
  void on(std::function<void(void)> const& action) {}
};

int main() {
  namespace Mouse = events::mouse;
  Handler handler{};
  handler.on<Mouse::Click::Left>([]() {});
}
```