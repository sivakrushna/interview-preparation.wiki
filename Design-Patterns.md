_******🧭 1. **Singleton **Pattern******_

📌 Purpose:
Ensure a class has only one instance and provide global access to it (like a Game Manager or Audio Manager).

✅ Unity Use Cases:
GameManager

AudioManager

UIManager

🧪 Example:
csharp
Copy
Edit
public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    void Awake()
    {
        // Ensure only one instance exists
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }

        Instance = this;
        DontDestroyOnLoad(gameObject);
    }

    public void StartGame()
    {
        Debug.Log("Game Started");
    }
}
🚨 Best Practice:
Use DontDestroyOnLoad for persistent managers.

Avoid using Singletons for everything — it introduces tight coupling.