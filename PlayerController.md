## `PlayerController.cs` - 役割と主要変数

* **役割:** プレイヤーキャラクターの制御全般
* **主要変数 ([SerializeField]はエディタで設定):**
    * `moveSpeed`: 移動速度
    * `horizontalLimit`: 移動可能な左右限界
    * `bullet`: 発射する弾のプレハブ
    * `firePoint`: 弾の発射基点 (Transform)
    * `initialRemainNum`: 初期残機
    * `blinkDuration`: 被弾後無敵(点滅)時間
    * `blinkInterval`: 点滅間隔
* **内部変数:**
    * `remainNum`: 現在の残機
    * `blinkCoroutine`: 点滅コルーチンの参照（実行中か判定用）

```csharp
// PlayerController.cs
using UnityEngine;
using System.Collections; // コルーチン用

public class PlayerController : MonoBehaviour
{
    [Header("Movement")]
    [SerializeField] float moveSpeed = 5f;
    [SerializeField] float horizontalLimit = 8.0f;

    [Header("Firing")]
    [SerializeField] GameObject bullet;
    [SerializeField] Transform firePoint;

    [Header("Health & Damage")]
    [SerializeField] int initialRemainNum = 3; // 初期残機
    [SerializeField] float blinkDuration = 1.0f; // 点滅時間
    [SerializeField] float blinkInterval = 0.1f; // 点滅間隔

    private int remainNum; // 現在の残機
    private Coroutine blinkCoroutine = null; // 点滅コルーチンの参照 (初期値はnull)

    // Startメソッドで残機を初期化
    void Start()
    {
        remainNum = initialRemainNum;
        // 必要ならここでUIに初期残機を表示
        // UIManager.Instance.UpdateLives(remainNum);
    }
}