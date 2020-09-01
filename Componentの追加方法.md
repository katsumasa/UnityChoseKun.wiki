大まかには以下のフローで作業を行います。

1. [ComponentKun.cs](https://github.com/katsumasa/UnityChoseKun/blob/master/Player/Scripts/Component/ComponentKun.cs)で定義されている[ComponentKunType](https://github.com/katsumasa/UnityChoseKun/blob/master/Player/Scripts/Component/ComponentKun.cs#L12) へ追加したいComponentのTypeを追加します。
2. [Player/Scripts/Component](https://github.com/katsumasa/UnityChoseKun/tree/master/Player/Scripts/Component)フォルダに[ComponentKun](https://github.com/katsumasa/UnityChoseKun/blob/master/Player/Scripts/Component/ComponentKun.cs)を継承したClassを追加します。ComponentKunはClassをRuntime/Editorの両方でシリアライズ/デシリアライズを実現する為のClassです。
3. [Editor/Scripts/Component](https://github.com/katsumasa/UnityChoseKun/tree/master/Editor/Scripts/Component)フォルダに[ComponentView](https://github.com/katsumasa/UnityChoseKun/blob/master/Editor/Scripts/Component/ComponentView.cs#L11)を継承したClassを追加します。[ComponentView](https://github.com/katsumasa/UnityChoseKun/blob/master/Editor/Scripts/Component/ComponentView.cs#L11)はEditor上でComponentの内容を編集する為のClassです。
4. [componentPairDict](https://github.com/katsumasa/UnityChoseKun/blob/master/Player/Scripts/Component/ComponentKun.cs#L36)と[GetComponentKunType](https://github.com/katsumasa/UnityChoseKun/blob/master/Player/Scripts/Component/ComponentKun.cs#L50)へ追加したいComponentと[ComponentKun](https://github.com/katsumasa/UnityChoseKun/blob/master/Player/Scripts/Component/ComponentKun.cs#L9)を継承したClassを登録します。




