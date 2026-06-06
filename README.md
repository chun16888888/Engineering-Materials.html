# Engineering-Materials.html
<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>工程材料筆記 - Ch08 機械失效與疲勞</title>
<style>
    body { font-family: "Microsoft JhengHei", Arial, sans-serif; line-height: 1.6; padding: 20px; max-width: 800px; margin: auto; background-color: #f9f9f9; }
    h1 { color: #333; text-align: center; }
    details { background: #fff; margin-bottom: 10px; border: 1px solid #ddd; border-radius: 5px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
    summary { font-size: 1.2em; font-weight: bold; cursor: pointer; padding: 15px; background-color: #e6f2ff; outline: none; border-radius: 5px; }
    summary:hover { background-color: #cce0ff; }
    .content { padding: 15px; border-top: 1px solid #ddd; }
    ul { margin-top: 0; }
    li { margin-bottom: 8px; }
    .formula { background-color: #f4f4f4; padding: 5px 10px; border-left: 4px solid #0055cc; font-family: monospace; display: inline-block;}
</style>
</head>
<body>

    <h1>Ch08 機械失效與疲勞 (Failure and Fatigue)</h1>

    <details>
        <summary>1. 延性破裂與脆性破裂 (Ductile vs. Brittle Failure)</summary>
        <div class="content">
            <ul>
                <li><b>延性破裂 (Ductile failure)：</b>通常是較理想的破裂方式，因為在斷裂前會有明顯的塑性變形作為<b>預警</b>，且通常會維持單一碎塊 [1, 2]。
                    <ul>
                        <li><b>特徵：</b>具有較大的斷面積縮減率 (%AR) 或伸長率 (%EL)，微觀下常觀察到微小孔洞 (microvoids) 的成核與成長，最終形成<b>杯錐狀 (cup-and-cone)</b> 斷裂面 [1-3]。</li>
                        <li><b>微觀結構：</b>破裂表面呈現酒窩狀或凹痕 (Dimples) [2]。</li>
                    </ul>
                </li>
                <li><b>脆性破裂 (Brittle failure)：</b>發生時<b>沒有預警</b>，變形量極小，且常常碎裂成許多碎塊 [1, 2]。
                    <ul>
                        <li><b>特徵：</b>斷裂面通常平坦且垂直於拉伸負載方向 [2, 4]。</li>
                        <li><b>微觀結構：</b>對於晶體材料，裂縫最容易沿著特定的晶面斷裂，稱為<b>劈裂 (cleavage)</b> [2, 4]。脆性破裂表面可分為穿晶破裂 (Transgranular，穿過晶粒) 與沿晶破裂 (Intergranular，沿著晶界) [4]。</li>
                    </ul>
                </li>
            </ul>
        </div>
    </details>

    <details>
        <summary>2. 應力集中與裂縫擴展 (Stress Concentration & Crack Propagation)</summary>
        <div class="content">
            <ul>
                <li><b>材料缺陷為應力集中源：</b>裂縫、孔洞或尖角等巨觀/微觀缺陷會造成局部應力大幅提升 [4, 5]。
                    <ul>
                        <li><b>Griffith 裂縫公式：</b> 裂縫尖端的最大應力 <span class="formula">σ<sub>m</sub> = 2σ<sub>0</sub>(a/ρ<sub>t</sub>)<sup>1/2</sup> = K<sub>t</sub>σ<sub>0</sub></span> [4, 5]。其中 a 為表面裂縫長度，ρ<sub>t</sub> 為裂縫尖端曲率半徑，σ<sub>0</sub> 為施加應力 [4, 5]。</li>
                        <li><b>應力集中因子 (K<sub>t</sub>)：</b> 定義為 <span class="formula">K<sub>t</sub> = σ<sub>m</sub> / σ<sub>0</sub></span> [4, 5]。當裂縫細長 (a 大且 ρ<sub>t</sub> 小) 時，K<sub>t</sub> 值會非常大 [4, 5]。</li>
                    </ul>
                </li>
                <li><b>裂縫擴展行為：</b>尖銳的裂縫比鈍的裂縫更容易擴散；延性材料在裂縫尖端會發生塑性變形，有助於將裂縫「鈍化 (blunts)」 [5, 6]。</li>
                <li><b>Griffith 脆性破裂理論：</b>裂縫的擴展是由於釋放了儲存的彈性應變能，同時產生新表面會增加表面能 [5, 6]。臨界應力為 <span class="formula">σ<sub>c</sub> = (2Eγ<sub>s</sub> / πa)<sup>1/2</sup></span> [6]。</li>
            </ul>
        </div>
    </details>

    <details>
        <summary>3. 破裂韌性與設計 (Fracture Toughness and Design)</summary>
        <div class="content">
            <ul>
                <li><b>破裂韌性 (Fracture Toughness, K<sub>c</sub>)：</b>量測材料在有裂縫存在時，阻止脆性破裂的性質，公式為 <span class="formula">K<sub>c</sub> = Yσ<sub>c</sub>√(πa)</span>，其中 Y 為與幾何形狀相關的無因次參數 [6, 7]。</li>
                <li><b>平面應變破裂韌性 (K<sub>Ic</sub>)：</b>當試片厚度遠大於裂縫尺寸時，K<sub>c</sub> 變成與厚度無關，此時稱為平面應變破裂韌性 [7, 8]。</li>
                <li><b>抗裂縫擴展的設計策略：</b>裂縫生長條件為 <span class="formula">K ≥ K<sub>c</sub></span>。最大且承受最高應力的裂縫會最先擴展 [8, 9]。
                    <ul>
                        <li>情境 1：已知材料的最大缺陷尺寸 (a<sub>max</sub>)，以此決定<b>安全設計應力</b> [8, 9]。</li>
                        <li>情境 2：已知設計應力，以此決定材料中容許的<b>最大缺陷尺寸</b> [8, 9]。</li>
                    </ul>
                </li>
            </ul>
        </div>
    </details>

    <details>
        <summary>4. 衝擊測試與延性-脆性轉移 (Impact Testing & DBTT)</summary>
        <div class="content">
            <ul>
                <li><b>夏比衝擊測試 (Charpy Impact Testing)：</b>利用擺錘擊打帶有 V 型缺口的試片，利用擺錘的初始與最終高度差來計算材料吸收的破壞能量 (衝擊能) [10, 11]。</li>
                <li><b>延性-脆性轉移溫度 (DBTT)：</b>某些材料在溫度下降到特定區間時，破壞行為會從延性轉為脆性 [10, 11]。
                    <ul>
                        <li><b>BCC 金屬 (如鐵) 與聚合物：</b>有明顯的 DBTT，在低溫下會變脆 [11]。</li>
                        <li><b>FCC 金屬 (如銅、鎳、鋁)：</b>無明顯 DBTT，在低溫下仍保持良好的延性 [11]。</li>
                    </ul>
                </li>
                <li><b>設計策略：</b>材料的使用環境溫度必須<b>高於 DBTT</b>，以避免低溫脆性破壞 (例如：二戰前的鐵達尼號與二戰時的自由輪，就是因為鋼材在室溫或低溫下低於 DBTT 而發生災難) [11]。</li>
            </ul>
        </div>
    </details>

    <details>
        <summary>5. 疲勞 (Fatigue)</summary>
        <div class="content">
            <ul>
                <li><b>定義：</b>金屬最常見的失效方式。由動態、變動應力 (fluctuating stress) 所引起的破壞，通常發生在遠低於材料抗拉強度 (TS) 或降伏強度 (σ<sub>y</sub>) 的應力下 [11, 12]。</li>
                <li><b>特徵：</b>疲勞破壞是災難性的、類似脆性的破裂 [11, 12]。</li>
                <li><b>S-N 曲線與疲勞壽命：</b>
                    <ul>
                        <li><b>疲勞極限 (Fatigue limit)：</b>某些材料存在一個應力振幅下限，只要應力低於此值，經過無限次循環也不會發生疲勞破壞 [11, 12]。</li>
                        <li>部分材料則<b>沒有疲勞極限</b>，無論應力多小，經過足夠的循環次數最終都會斷裂 [11, 12]。</li>
                    </ul>
                </li>
                <li><b>影響疲勞壽命的因素與改善方法：</b>
                    <ul>
                        <li><b>平均應力：</b>平均應力增加會使疲勞壽命 (N<sub>f</sub>) 下降 [12, 13]。</li>
                        <li><b>表面效應：</b>絕大多數疲勞裂縫從表面產生。表面刮痕、粗糙度會降低壽命；而<b>拋光</b>表面可增加疲勞壽命 [12, 13]。</li>
                        <li><b>設計因素：</b>應避免銳角設計，並移除應力集中源 (例如使用圓角 fillet 代替銳角) [12, 13]。</li>
                        <li><b>表面處理：</b>利用珠擊處理 (shot peening) 或滲碳 (carburizing) 在材料表面產生<b>壓縮應力</b>，可大幅改善疲勞抗力 [12, 13]。</li>
                    </ul>
                </li>
            </ul>
        </div>
    </details>

</body>
</html>
