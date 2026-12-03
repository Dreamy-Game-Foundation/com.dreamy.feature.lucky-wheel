# Dreamy Lucky Wheel

<!-- DREAMY-QUICKSTART:START -->
## Dùng nhanh

Bản đồ API đọc từ source; xem signature tại file được dẫn trước khi gọi. Các thao tác dưới đây không thay thế hướng dẫn tích hợp hoặc bằng chứng runtime.

- [`LuckyWheelInstaller.RegisterConfig`](Runtime/Installation/LuckyWheelInstaller.cs)
- [`LuckyWheelInstaller.Install`](Runtime/Installation/LuckyWheelInstaller.cs)
- [`LuckyWheelModel.GetState`](Runtime/Domain/LuckyWheelModel.cs)
- [`LuckyWheelModel.TrySpin`](Runtime/Domain/LuckyWheelModel.cs)
- [`LuckyWheelModel.RetryPendingGrant`](Runtime/Domain/LuckyWheelModel.cs)

**Asmdef:** `Dreamy.LuckyWheel.Runtime`.

**Dependency:** `com.dreamy.core` ≥ 1.1.2, `com.dreamy.dataconfig` ≥ 0.2.0, `com.dreamy.datasave` ≥ 0.2.0, `com.dreamy.feature.economy` ≥ 0.1.0, `com.dreamy.feature` ≥ 0.1.0, `com.dreamy.ui` ≥ 0.2.0, `com.unity.nuget.newtonsoft-json` ≥ 3.2.1, `com.unity.ugui` ≥ 2.0.0, `com.cysharp.unitask` ≥ 2.5.10.

Cài dependency trước khi import sample. Khởi tạo tại composition root, truyền dependency xuống consumer; owner giải phóng subscription/tác vụ/handle khi kết thúc. Đọc README đầy đủ để chọn integration/sample đúng owner.
<!-- DREAMY-QUICKSTART:END -->

`com.dreamy.feature.lucky-wheel` selects a weighted reward, persists the selected outcome, grants it through the shared economy wallet, then asks the host view to reveal that result. The animation never decides the reward.

## Bootstrap

Register the config before `IDataConfigService.InitializeAsync`:

```csharp
LuckyWheelInstaller.RegisterConfig(dataConfig);
```

After DataConfig, Datasave and a persistent `IResourceWallet` are ready:

```csharp
LuckyWheelInstaller.Install();
```

The wallet must treat a repeated `ResourceGrantRequest.TransactionId` as success without granting twice. A pending result is saved before the wallet is called, so a restart retries the same transaction and reveals the same segment.

## Sample

Import **Lucky Wheel Feature** from Package Manager. `LuckyWheelPanel.prefab` is a prefab variant of `com.dreamy.feature/Runtime/Prefabs/BaseFeaturePanel.prefab`. The sample contains six rewards and a coroutine-driven ease-out spin animation. LuckyWheelFeatureInstaller receives the host's persistent save and wallet; no memory-only fallback is installed.

Device UTC and local random selection are appropriate for offline casual games, not server-authoritative or regulated rewards.

## Production integration and presenter lifecycle

The editable integration entry point is `LuckyWheelFeatureInstaller` in Samples~. Runtime `LuckyWheelInstaller` remains available for custom UI; games using the supplied views call only the feature installer. All presenters implement the engine-independent `IPanelPresenter` lifecycle in `Dreamy.UI.Presentation`.

```csharp
LuckyWheelFeatureInstaller.RegisterConfig(dataConfig); // Before dataConfig.InitializeAsync.
// After config/save/wallet readiness, using the same factory as other features:
LuckyWheelFeatureInstaller.Install(factory, config, save, wallet, clock, random);
// Or reuse a host-owned service: LuckyWheelFeatureInstaller.Install(factory, service);
```

Dependencies in this example belong to the composition root. No installer creates an in-memory wallet/save fallback. Model/service own rewards and checkpoints; views only render state and emit intent. Add direct asmdef references to the integration assembly and Dreamy.UI.Presentation wherever their APIs are used.

After assigning the shared factory to the scene's PanelManager, any caller can open `LuckyWheelPanel` with Show/Transition by address, or Show with a prefab. Each opening creates one presenter; close, disable, destroy or failed show release it. Cached reopen creates a fresh presenter. No per-feature controller is required.

Sandbox validation: `python3 LocalPackages/com.dreamy.feature.settings/Tests~/validate-settings.py --shop --features`. This compiles runtime/integration/sample assemblies against their declared references and runs pure managed model/presenter regressions. Unity scene/coroutine/raycast lifecycle still requires Editor/PlayMode validation.
