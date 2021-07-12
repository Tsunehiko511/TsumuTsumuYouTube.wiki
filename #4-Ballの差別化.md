## 目標
* ボールの種類を増やす

## BallGerator.cs

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BallGenerator : MonoBehaviour
{
    // Ballを生成
    [SerializeField] GameObject ballPrefab = default;
    // 画像の設定
    // ・設定する画像を用意
    [SerializeField] Sprite[] ballSprites = default;

    private void Start()
    {
        StartCoroutine(Spawns(40));
    }

    public IEnumerator Spawns(int count)
    {
        for (int i = 0; i < count; i++)
        {
            Vector2 pos = new Vector2(Random.Range(-0.2f,0.2f),8f);
            Instantiate(ballPrefab, pos, Quaternion.identity);
            // 画像の設定
            yield return new WaitForSeconds(0.04f);
        }
    }
}
```

## ボールの画像を設定する
<img width="289" alt="スクリーンショット 2021-07-12 23 52 50" src="https://user-images.githubusercontent.com/53932961/125308924-49db1600-e36c-11eb-9065-67a822497013.png">

## 生成時に画像を変更するようコードを修正する
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BallGenerator : MonoBehaviour
{
    // Ballを生成
    [SerializeField] GameObject ballPrefab = default;
    // 画像の設定
    // ・設定する画像を用意
    [SerializeField] Sprite[] ballSprites = default;

    private void Start()
    {
        StartCoroutine(Spawns(40));
    }

    public IEnumerator Spawns(int count)
    {
        for (int i = 0; i < count; i++)
        {
            Vector2 pos = new Vector2(Random.Range(-0.2f,0.2f),8f);
            GameObject ball = Instantiate(ballPrefab, pos, Quaternion.identity);
            // 画像の設定
            int ballID = Random.Range(0, ballSprites.Length); // 0,1,2,3,4
            ball.GetComponent<SpriteRenderer>().sprite = ballSprites[ballID];
            yield return new WaitForSeconds(0.04f);
        }
    }
}
```