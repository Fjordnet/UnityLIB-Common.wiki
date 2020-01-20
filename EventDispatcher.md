# EventDispatcher

EventDispatcher is a pub/sub event system that provides asynchronous messaging between classes to mitigate hard dependencies. 

## Example Usage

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