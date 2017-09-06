## Make EventHandler inheritable in order to enable user to add custom handlers (X360 controller, etc)
```cpp
class EventHandler : private api::BaseHandlerComponent { // Removed final qualifier
    using Action = std::function<void(void)>;
  public:
    EventHandler();
    using api::BaseHandlerComponent::get;
    void update();
    void on_quit(Action const& fun);
    void on_press(KeyCode code, Action const& fun);
    void on_click(ClickCode code, Action const& fun);
   
  protected:
    using api::BaseHandlerComponent::add; // Added

  private:
    void handle_actions();
    KeyboardStateHandler& keyboard_handler_;
    MouseStateHandler& mouse_handler_;
    std::function<void(void)> on_quit_;
    bool on_quit_defined_;
    std::map<KeyCode, Action> key_actions_;
    std::map<ClickCode, Action> click_actions_;
  };
```
And then:
```cpp
class ExtendedEventHandler final : public EventHandler {
public:
  ExtendedEventHandler();
  void update();
  // ...
private:
  X360ControllerHandler& controller_;
};

ExtendedEventHandler::ExtendedEventHandler()
  : EventHandler(), controller_(add<X360ControllerHandler>())
{
}

void ExtendedEventHandler::update() {
  controller_.update();
  EventHandler::update();
}
```