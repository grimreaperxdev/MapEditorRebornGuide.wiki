# How to create an interactable button?

to create an interactable button you need to record the interaction with the button, doing ```ProjectMER.Events.Handlers.Schematic.ButtonInteracted += OnButtonInteracted;```, once you have done this procedure you will have to create the event, doing ```private void ButtonInteracted(ButtonInteractedEventArgs ev)``` and write your condition.