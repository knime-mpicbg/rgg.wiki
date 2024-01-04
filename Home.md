# Components providing Input

| Element || Size | Screenshot | Minimal Example RGG-Code |
| ---- | ---- | ---- | ---- | ---- |
| *Bool* ||| no GUI | `<bool var="booleanValue"/>` |
| [*Checkbox*](Elements/Checkbox) | :heavy_check_mark:|1| ![checkbox](https://github.com/knime-mpicbg/rgg/assets/740926/1590f6bc-966d-44ec-af4c-e141634bd352)|`<checkbox var="checkboxValue" label="Checkbox"/>`|
| *Combobox*  | :heavy_check_mark:|2|![combobox](https://github.com/knime-mpicbg/rgg/assets/740926/019e56dc-1f05-4f7c-a09b-004169ff60dc)| `<combobox var="comboboxValue" label="Combobbox" items="item 1,item2,item 3"/>` |
| *Filechooser* ||3| ![filechooser](https://github.com/knime-mpicbg/rgg/assets/740926/dad9490d-94c0-43df-aea9-70dc6e66e27c) | `<filechooser var="selectedFile" label="Filechooser"/>` |
| *Listbox* | :heavy_check_mark:|1| ![listbox](https://github.com/knime-mpicbg/rgg/assets/740926/14f22f50-18ba-4c26-83c6-07873077b282) | `listboxValues = c(<listbox label="Listbox" items="item 1,item 2,item 3"/>)` |
| *Radiobutton* ||1| ![radiobutton](https://github.com/knime-mpicbg/rgg/assets/740926/25aec653-376b-4062-948f-577d881fd8fd) | `<radiobutton var="radioValue1" label="option 1" button-group="bg"/><radiobutton var="radioValue2" label="option 2" button-group="bg"/><radiobutton var="radioValue3" label="option 3" button-group="bg"/>` |
| *Slider* ||2| ![slider](https://github.com/knime-mpicbg/rgg/assets/740926/6d48a2bd-7a72-4259-8698-dd486ed4bbeb) | `<slider var="sliderValue" label="Slider"/>` |
| *Textfield* | :heavy_check_mark: |2| ![textfield](https://github.com/knime-mpicbg/rgg/assets/740926/8486ecc4-af87-4d4b-aa75-1da8759cfba6) | `<textfield var="textfieldValue" label="Textfield"/>` |
| *Panellistbox* | :heavy_check_mark: |1| ![panellistbox](https://github.com/knime-mpicbg/rgg/assets/740926/e5260c04-72eb-42bc-8ce6-e8ae0c05a2fb) | `panellistboxValues = c(<panellistbox label="twopanellistbox" items="item 1,item 2,item 3"/>)` |
| *Vector* |  :heavy_check_mark: |1+len| ![vector](https://github.com/knime-mpicbg/rgg/assets/740926/4ca6f631-49a7-4147-9834-648dd0a60a36) | `<vector var="vectorValue" label="Vector" size="2"/>` |

# Static Components

| Element || Screenshot | Minimal Example RGG-Code |
| ---- | ---- | ---- | ---- |
| *H1...H6* | :heavy_check_mark: | ![heading](https://github.com/knime-mpicbg/rgg/assets/740926/56efdaa5-13cc-4df3-b133-b6175faa10aa) | `<h1 text="RGG Elements"/>` |
| *Img* ||| `<img src="exampleImage.png"/>` |
| *Label* ||||
| *Labelarea* | :heavy_check_mark: | ![labelarea](https://github.com/knime-mpicbg/rgg/assets/740926/7a747cbe-c45b-4e67-843c-5486b4fce470) | `<labelarea>The quick brown fox jumps over the lazy dog. The quick brown fox jumps over the lazy dog. The quick brown fox jumps over the lazy dog.</labelarea>` |
| *Separator* | :heavy_check_mark: | ![separator](https://github.com/knime-mpicbg/rgg/assets/740926/4dbbaa4a-c2e5-4f01-976d-69452a73d394) | `<separator/>` |


# Layout Components 
| Element || Description | Minimal Example RGG-Code |
| ---- | ---- | ---- | ---- |
| *Gaprow* | :heavy_check_mark: | row gap with adjustable height | `<gaprow/>` |
| *Group* | :heavy_check_mark: | group components | `<group></group>` |
| *Horizontalbox* | :heavy_check_mark: | contained components are aligned horizontally | `<hbox></hbox>` |
| *Verticalbox* | :heavy_check_mark: | contained components are aligned vertically | `<vbox></vbox>` |
