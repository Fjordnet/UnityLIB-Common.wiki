# CoroutineSurrogate

CoroutineSurrogate is a MonoBehaviour that provides Coroutine functionality to non-MonoBehaviour classes. Simply call CoroutineSurrogate.Run() with a IEnumerator returning method.

# Code Example

```
class ExampleClass
{
	public function ExampleMethod()
	{
		CoroutineSurrogate.Run(ExampleCoroutine());
	}

	private IEnumerator ExampleCoroutine()
	{
		Debug.Log("Before the delay.");
		yield return new WaitForSeconds(1.0f);
		Debug.Log("After the delay.");
	}
}
```