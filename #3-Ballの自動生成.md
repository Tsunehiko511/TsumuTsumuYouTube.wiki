## 目標
* ボールを自動で生成する

## Scriptの準備
* Assets配下に「Scripts」フォルダを作成し、「BallGenerator」Scriptを作成
<img width="389" alt="スクリーンショット 2021-07-12 23 09 11" src="https://user-images.githubusercontent.com/53932961/125301690-30cf6680-e366-11eb-9f74-2f9bb8a55528.png">

## Prefabの準備
* Assets配下に「Prefabs」フォルダを作成し、ヒエラルキー上のボールをドラッグドロップ
* Prefab化したボールの名前を「Ball」に変更し、ヒエラルキーにあった元のボールは削除する
<img width="369" alt="スクリーンショット 2021-07-12 23 17 07" src="https://user-images.githubusercontent.com/53932961/125303108-85271600-e367-11eb-8d08-fecb3c92148f.png">

## BallGenerator.cs
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BallGenerator : MonoBehaviour
{
    // Ballを生成
    // ・BallのPrefabを用意
    // ・Instantiateしてやる
    [SerializeField] GameObject ballPrefab = default;

    private void Start()
    {
        Spawns();
    }

    public void Spawns()
    {
        Instantiate(ballPrefab);
    }
}
```

## 再生して確認してみる
* ヒエラルキー上に空のオブジェクトを作成し、BallGeneratorに名前を変更
* BallGenerator.csを作成したオブジェクトにアタッチ
* Ball Prefabに作成したボールのPrefabをアタッチ
<img width="290" alt="スクリーンショット 2021-07-12 23 25 14" src="https://user-images.githubusercontent.com/53932961/125304350-7db43c80-e368-11eb-981c-47f5634874c1.png">

## 複数のボールを生成するように変更する
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BallGenerator : MonoBehaviour
{
    // Ballを生成
    // ・BallのPrefabを用意
    // ・Instantiateしてやる
    [SerializeField] GameObject ballPrefab = default;

    private void Start()
    {
        Spawns();
    }

    public void Spawns()
    {
        for (int i = 0; i < 10; i++)
        {
            Instantiate(ballPrefab);
        }
    }
}
```

## ボールが生成される場所をランダムな位置に変更する
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BallGenerator : MonoBehaviour
{
    // Ballを生成
    // ・BallのPrefabを用意
    // ・Instantiateしてやる
    [SerializeField] GameObject ballPrefab = default;

    private void Start()
    {
        Spawns();
    }

    public void Spawns()
    {
        for (int i = 0; i < 10; i++)
        {
            Vector2 pos = new Vector2(Random.Range(-0.2f,0.2f),8f);
            Instantiate(ballPrefab, pos, Quaternion.identity);
        }
    }
}
```

## ボールの生成にラグをもたせる
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BallGenerator : MonoBehaviour
{
    // Ballを生成
    // ・BallのPrefabを用意
    // ・Instantiateしてやる
    [SerializeField] GameObject ballPrefab = default;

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
            yield return new WaitForSeconds(0.04f);
        }
    }
}
```