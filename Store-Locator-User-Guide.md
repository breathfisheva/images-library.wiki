## Agenda
- Store Locator Walk-Through
- Normal Flow 
- Search Flow
- Show Store Location On a Map Flow
- Search Nearby stores (Not Authorization)
- Selector Page Information
- Store List Page Information

<br/>

## Store Locator Walk-Through
the store locator function will let you find the stores list according to the specific country/state/city, or find the nearby store list.

<br/>


## Normal Flow 

we can find a store and check the store detail information using the following steps:
- Open the BBY Mini Program
- Click "门店查询" on the bottom of the page
<img src="https://user-images.githubusercontent.com/24584325/65225338-8f738280-daf7-11e9-8a6d-8c9ca07cfbe2.png" width="300" align=center/>

- Click "允许"location permission , then will show a nearby stores list
<img src="https://user-images.githubusercontent.com/24584325/65225483-d06b9700-daf7-11e9-9733-01e22d498e74.png" width="300" align=center/>

- Click "查看详情", then will show the store detail page。
<img src="https://user-images.githubusercontent.com/24584325/65228429-0bbc9480-dafd-11e9-8ad1-e0f2e20258cc.png" width="300" align=center/>

<br/>
<br/>

## Search Flow

we can find a stores list according to country/state/city. 
- Open the BBY Mini Program
- Click "门店查询" on the bottom of the page
<img src="https://user-images.githubusercontent.com/24584325/65225338-8f738280-daf7-11e9-8a6d-8c9ca07cfbe2.png" width="300" align=center/>

- Click "允许" Or "拒绝" location permission
<img src="https://user-images.githubusercontent.com/24584325/65225483-d06b9700-daf7-11e9-9733-01e22d498e74.png" width="300" align=center/>

- Click "请选择城市“ on the left-top corner (if you select "拒绝")  ||  Click 城市名 on the left-top corner （if you select "允许"。）
<img src="https://user-images.githubusercontent.com/24584325/65225494-d3668780-daf7-11e9-8d12-f3b9f0ee1104.png" width="300" align=center/>

- Select Country then click "确定“， then will list all the stores belong to this country.
- Select Country/state, then click "确定“， then will list all the stores belong to this state.
- Select Country/state/city, then click "确定“， then will list all the stores belong to this city.
<img src="https://user-images.githubusercontent.com/24584325/65225499-d5c8e180-daf7-11e9-8b55-48f15cd42403.png" width="300" align=center/>

<br/>
<br/>

## Show Store Location On a Map Flow

we can check the store location on a default map (tencent map), or select preference map tool.
- Open the BBY Mini Program
- Click "门店查询" on the bottom of the page
<img src="https://user-images.githubusercontent.com/24584325/65225338-8f738280-daf7-11e9-8a6d-8c9ca07cfbe2.png" width="300" align=center/>

- Click "允许"location permission , then will show a nearby stores list
<img src="https://user-images.githubusercontent.com/24584325/65225483-d06b9700-daf7-11e9-9733-01e22d498e74.png" width="300" align=center/>

- Click store address, then will pin the store address on tencent map
<img src="https://user-images.githubusercontent.com/24584325/65228429-0bbc9480-dafd-11e9-8ad1-e0f2e20258cc.png" width="300" align=center/>

- Click the red icon on the right-bottom, then will show a map list 
<img src="https://user-images.githubusercontent.com/24584325/65229215-7de1a900-dafe-11e9-876d-8e3e5aaaa201.png" width="300" align=center/>

- We can select the preference map to open the store's address
<img src="https://user-images.githubusercontent.com/24584325/65229397-c9945280-dafe-11e9-83d5-8d2f69d2e09a.png" width="300" align=center/>

## Search Nearby stores (Not Authorization)

you also can search the nearby stores, if you don't authorization the location at the first time.
- Open the BBY Mini Program
- Click "门店查询" on the bottom of the page
<img src="https://user-images.githubusercontent.com/24584325/65225338-8f738280-daf7-11e9-8a6d-8c9ca07cfbe2.png" width="300" align=center/>

- Click "拒绝"location permission， then will show global flagship store list on landing page
<img src="https://user-images.githubusercontent.com/24584325/65225483-d06b9700-daf7-11e9-9733-01e22d498e74.png" width="300" align=center/>

- Click "请选择城市“ on the left-top corner
<img src="https://user-images.githubusercontent.com/24584325/65225494-d3668780-daf7-11e9-8d12-f3b9f0ee1104.png" width="300" align=center/>

- Click "附近" on the right-top corner, then show a permission popup
<img src="https://user-images.githubusercontent.com/24584325/65225499-d5c8e180-daf7-11e9-8b55-48f15cd42403.png" width="300" align=center/>

- Click "前往授权" on the permission popup, and grant the permission
<img src="https://user-images.githubusercontent.com/24584325/65226132-ee85c700-daf8-11e9-8971-74c7b9120a9f.png" width="300" align=center/>

- Click back button on the left-top corner, then can see the stores list show. 

<br/>

## Selector Page Information

#### Language on Selector 
- country: Chinese
- state/city: if have Chinese translation then will show Chinese. otherwise will show english. 
> for now the inland China, HK, Macao and Taiwan using Chinese, others using English

#### logic
- show the state/city return from the api
- if the api not return the state or city, then show "全部"

<br/>

## Store List Page Information

#### Language on Store List
- China: Chinese
- Other country: 
   - address:
      - if have local language show local language
      - if not show english 
   - other fields:
      - show Chinese/english

#### Store list order
- nearby store list: 
    - order by distance
- other store list:
    - the flagship store always in front of the normal store.

#### "查看详情" button
- for the store which have detail should have "查看详情" button, click this button will open the detail page.
- for the store which don't have detail should don't have "查看详情" button.


#### Other store contents
- distance(only show on the nearby store list)
- store image (if a store have image should show image)
- store name 
- store location (you can using a default map app to open it, or also can select a preference map to open it).
- phone number (you can click it to dial the phone directly)
- store today business hour （you can expand it to show whole week business hour)
- store services description (if a store have services description will show it, if not will hide it)



<br/>


