## 目標
* ボムを実装する

## ボムの画像を準備する
* BallGenerator.cs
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
    // ボムの生成
    // ・画像
    // ・ボムである目印をつける
    [SerializeField] Sprite bombSprite = default;

    public IEnumerator Spawns(int count)
    {
        for (int i = 0; i < count; i++)
        {
            Vector2 pos = new Vector2(Random.Range(-0.2f,0.2f),8f);
            GameObject ball = Instantiate(ballPrefab, pos, Quaternion.identity);
            // 画像の設定
            int ballID = Random.Range(0, ballSprites.Length); // 0,1,2,3,4:-1はボム

            // もしボムなら ballID = -1
            // それ以外なら 今までと同じ
            if (Random.Range(0,100) < 30) // 30%の確率でtrueになる
            {
                ballID = -1;
                ball.GetComponent<SpriteRenderer>().sprite = bombSprite;
            }
            else
            {
                ball.GetComponent<SpriteRenderer>().sprite = ballSprites[ballID];
            }
            ball.GetComponent<Ball>().id = ballID;
            yield return new WaitForSeconds(0.04f);
        }
    }
}
```

* BallGeneratorのInspectorからボムの画像にDiamondをセットする
<img width="485" alt="スクリーンショット 2021-07-13 17 30 58" src="https://user-images.githubusercontent.com/53932961/125419051-b3d13945-cb1d-48cd-87b7-8dea33651a54.png">

## Ball.cs
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Ball : MonoBehaviour
{
    public int id;
    [SerializeField] GameObject explosionPrefab = default;

    public void Explosion()
    {
        Destroy(gameObject);
        // 爆破エフェクトを生成して破壊
        GameObject explosion = Instantiate(explosionPrefab, transform.position, transform.rotation);
        Destroy(explosion, 0.2f);
    }

    public bool IsBomb()
    {
        //if (id == -1)
        //{
        //    return true;
        //}
        //return false;

        return id == -1;
    }
}
```
## GameSystem.cs
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class GameSystem : MonoBehaviour
{
    // のこり
    // ・上から落とす:消した数だけ：済
    // ・スコア:消した数×100：済

    // ・ドラッグの時
    // 　・Ballを少し大きくする:Ballをリストに追加するとき大きくする：済
    // 　・色をかえる：済
    // ・弾けるエフェクト：済
    // ・パラメータ調節：済

    // ・音（リクエストがあれば）
    // ・タイトル（リクエストがあれば）
    // ・カウントダウン（リクエストがあれば）

    [SerializeField] BallGenerator ballGenerator = default;
    bool isDragging;
    [SerializeField] List<Ball> removeBalls = new List<Ball>();
    Ball currentDraggingBall;
    int score;
    [SerializeField] Text scoreText = default;


    void Start()
    {
        score = 0;
        AddScore(0);
        StartCoroutine(ballGenerator.Spawns(ParamsSO.Entity.initBallCount));
    }

    void AddScore(int point)
    {
        score += point;
        scoreText.text = score.ToString();
    }

    void Update()
    {
        if (Input.GetMouseButtonDown(0))
        {
            // 右クリックを押し込んだ時:ボムなら周囲を含めて爆破
            OnDragBigin();
        }
        else if (Input.GetMouseButtonUp(0))
        {
            // 右クリックを離した時
            OnDragEnd();
        }
        else if (isDragging)
        {
            OnDragging();
        }
    }

    void OnDragBigin()
    {
        // マウスによるオブジェクトの判定
        // ・Ray
        Vector2 mousePosition = Camera.main.ScreenToWorldPoint(Input.mousePosition);
        RaycastHit2D hit = Physics2D.Raycast(mousePosition, Vector2.zero);
        if (hit && hit.collider.GetComponent<Ball>())
        {
            Ball ball = hit.collider.GetComponent<Ball>();
            // ボムなら周囲を含めて爆破
            // それ以外なら通常通り
            if (ball.IsBomb())
            {
                // 爆破
            }
            else
            {
                AddRemoveBall(ball);
                isDragging = true;
            }
        }
    }
    void OnDragging()
    {
        // Debug.Log("ドラッグ中");
        Vector2 mousePosition = Camera.main.ScreenToWorldPoint(Input.mousePosition);
        RaycastHit2D hit = Physics2D.Raycast(mousePosition, Vector2.zero);
        if (hit && hit.collider.GetComponent<Ball>())
        {
            // ・同じ種類&距離が近かったらListに追加
            //  ・何と？=>現在ドラッグしているオブジェクトと
            Ball ball = hit.collider.GetComponent<Ball>();

            // 同じ種類
            if (ball.id == currentDraggingBall.id)
            {
                // 距離が近い
                float distance = Vector2.Distance(ball.transform.position,currentDraggingBall.transform.position);
                if (distance < ParamsSO.Entity.ballDistance)
                {
                    AddRemoveBall(ball);
                }
            }
        }
    }
    void OnDragEnd()
    {
        int removeCount = removeBalls.Count;
        if (removeCount >= 3)
        {
            for (int i = 0; i < removeCount; i++)
            {
                removeBalls[i].Explosion();
            }
            StartCoroutine(ballGenerator.Spawns(removeCount));
            AddScore(removeCount * ParamsSO.Entity.scorePoint);
        }
        // 全てのremoveBallのサイズを戻す
        for (int i = 0; i < removeCount; i++)
        {
            removeBalls[i].GetComponent<SpriteRenderer>().color = Color.white;
            removeBalls[i].transform.localScale = Vector3.one;
        }
        removeBalls.Clear();
        isDragging = false;
    }

    void AddRemoveBall(Ball ball)
    {
        currentDraggingBall = ball;
        if (removeBalls.Contains(ball) == false)
        {
            ball.transform.localScale = Vector3.one * 1.4f;
            ball.GetComponent<SpriteRenderer>().color = Color.yellow;
            removeBalls.Add(ball);
        }
    }
}
```