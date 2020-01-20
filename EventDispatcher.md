# EventDispatcher

EventDispatcher is a pub/sub event system that provides asynchronous messaging between classes. It is strongly recommended that mid- to large-size projects make use of EventDispatcher or another messaging system in order to mitigate the number of hard class-to-class dependencies.

## Usage Guide

* When used in MonoBehaviours, it is recommended to call RegisterListener in OnEnable and UnregisterListener in OnDisable to ensure that no event handler methods are being called while the object is inactive.
* Always be sure to error-check your casting operations in the event handler methods.
* While not strictly required, defining string literals like event names in a static class eliminates errors due to typographical mistakes and ensures that changes are quick and simple.

## Example Code

```
class ExampleSender : MonoBehaviour
{
	private int numTimesSpacePressed = 0;
	private void Update()
	{
		if (Input.GetKey(KeyCode.Space))
		{
			++numTimesSpacePressed;
			EventDispatcher.Instance.Dispatch("spacePressedEvent", this, numTimesSpacePressed);
		}
	}
}

...

class ExampleHandler : MonoBehaviour
{
	private void OnEnable()
	{
		EventDispatcher.Instance.RegisterListener("spacePressedEvent", OnSpacePressedEvent);
	}
	
	private void OnDisable()
	{
		EventDispatcher.Instance.UnregisterListener("spacePressedEvent", OnSpacePressedEvent);
	}
	
	private void OnSpacePressedEvent(object sender, object args)
	{
		int numTimes = (int)args;
		Debug.LogFormat("Space was pressed {0} times.", numTimes);
	}
}
```