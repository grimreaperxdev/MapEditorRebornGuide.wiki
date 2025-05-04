# How to create an interactable button?

to create an interactable button you need to record the interaction with the button, doing ```ProjectMER.Events.Handlers.Schematic.ButtonInteracted += OnButtonInteracted;```, once you have done this procedure you will have to create the event, doing ```private void ButtonInteracted(ButtonInteractedEventArgs ev)``` and write your condition.

## Example

        public override void OnEnabled()
        {
            ProjectMER.Events.Handlers.Schematic.ButtonInteracted += OnButtonInteracted;
        }

        public override void OnDisabled()
        {
            ProjectMER.Events.Handlers.Schematic.ButtonInteracted -= OnButtonInteracted;
        }

        private void ButtonInteracted(ButtonInteractedEventArgs ev)
        {
            if (ev.Button.Type == ItemType.Adrenaline)
            {
                Log.Info("Someone touched a button!");
            }
        }