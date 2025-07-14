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

🧭 2. Factory Pattern
📌 Purpose:
Create objects without exposing the instantiation logic to the client. Useful for spawning enemies, weapons, powerups, etc.

✅ Unity Use Cases:
Enemy factory

Weapon creator

Item spawner

🧪 Example:
csharp
Copy
Edit
public enum EnemyType { Orc, Goblin }

[System.Serializable]
public class EnemyPrefabData
{
    public EnemyType type;
    public GameObject prefab;
}

public class EnemyFactory : MonoBehaviour
{
    public EnemyPrefabData[] enemyPrefabs;

    public GameObject CreateEnemy(EnemyType type, Vector3 position)
    {
        var data = enemyPrefabs.FirstOrDefault(e => e.type == type);
        if (data != null)
        {
            return Instantiate(data.prefab, position, Quaternion.identity);
        }
        return null;
    }
}
csharp
Copy
Edit
// Usage
enemyFactory.CreateEnemy(EnemyType.Orc, spawnPoint.position);
