# 衛星熱平衡模擬 Satellite Thermal Balance

單一自包含 `index.html`（零外部相依）的教學網站：五節點熱網路（結構艙、電池、酬載、散熱板、太陽能板）在軌道熱環境中暫態求解——太陽直射、地球紅外、反照率（albedo）隨軌道相位變化，β 角與圓柱地影決定食比例，節點間傳導＋輻射耦合，半隱式 Newton 法解 T⁴ 非線性項。

- 軌道預設 LEO 550／SSO 800／MEO 8000／GEO；可調高度、β 角、反照率、內部耗散、散熱板面積、MLI 等效輻射率、吸收率。
- 輸出：節點溫度歷程（含食陰影）、軌道平均熱流收支與能量守恆殘差、電池加熱器工作比、散熱板尺寸表（radiator sizing）、β 角掃描。
- `window.__app` 暴露 `eclipseFraction`、`orbitPeriodMin`、`equilibriumTemp`、`radiatorArea`、`envFluxes`、`simulate`、`betaSweep`。

⚠️ 節點與視因子皆為示意／教學模型；非營利教育用途，不可用於真實衛星熱設計。
