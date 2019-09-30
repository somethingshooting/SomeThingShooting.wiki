## UniRxの基本的な型 
- `Subject<T>`  
  - `OnNext(T);`をすることでSubscribeされている関数が走ります
- `ReactiveProperty<T>`
  - `OnNext(T);`を必要とせず、値が変更されたタイミングでSubscribeされている関数が走ります

- `Subscribe`の仕方
  - IObserbableを継承したクラスに対してのみ可能(SubjectやReactivePropertyも継承しています)  
IObserbable.Subscribe(指定している型 => 処理) と記述します  
指定している型というのは宣言時に'T'としている部分です int や string等の型がそれに当たります
処理には関数を書いてもいいですし { } を用いて直接記述も可能です(1行なら{}は必要ない)
Subscribeはいくつ書いても構いません

具体的な使い方例(ReactivePropertyの例)
``` C#
public ReactiveProperty<int> HP;
private void Start() {
    HP.Subscribe(hp => Debug.Log("HPが" + hp + "になりました"));

    HP.Where(hp => hp < 0) //if (hp < 0) のイメージ
      .Subscribe(_ => OnDied());
}

private void OnDied() {
    debug.Log("死にました");
}
```