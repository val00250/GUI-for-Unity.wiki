# 駅すぱあとWebサービス for Unity - チュートリアル

 * **はじめに**

 駅すぱあとWebサービスのURLと認証キーの設定が必要になります。<br>
 下記の手順にてURLとキーを設定してください。<br>

  1. Unityのプロジェクトを新規作成します
  2. Assets以下をプロジェクトにコピーします
  3. Assets/EkispertWebService/Scenes/EkispertWebService.unityを開きます
  4. Hierarchyの中から「EkispertWebService」を選択します
  5. Inspector内の「Ekispert Web Service (Script)」のUrlとKeyを書き換えます

 **URlの設定内容**

 |プラン|	URLの値|
 |---|---|
 |無償版|http://api.ekispert.com/v1/|
 |有償版(http)|http://api.ekispert.jp/v1/|
 |有償版(https)|https://api.ekispert.jp/v1/|

 * **メソッド**

 | 書式 | 引数 | 解説 |
 | ---- | ------ | ---- |
 | SearchCorporation(string) | 会社名 | 運行会社を検索します |
 | SearchRail(string) | 路線名 | 路線名を検索します |
 | SearchCorporationToRail(string) | 会社名 | 運行会社を指定して路線名一覧を取得します |
 | SearchStation(string) | 駅名 | 駅名を検索します |
 | SearchRailToStation(string) | 路線名 | 路線名を指定して駅名一覧を取得します |

 * **変数**

 | 変数名 | 型  | 説明 |
 | ------ | --- | ---- |
 | Url | string | 駅すぱあとWebサービスのURL |
 | Key | string | 認証キー(アクセスキー) |
 | Api | enum | 利用するAPI |
 | Type | string | 交通種別を特定するためのパラメータ |
 | PrefectureCode | string | 都道府県を固定するためのパラメータ |
 | Name | string | 各APIで指定する名称 |
 | ResultList | string[] | 結果を格納する配列 |
 | Message | string | APIの実行結果 |
 | IsSuccess | bool | 実行の可否 |

 * **定数**

 **交通種別**

 | 交通種別 | 値  |
 | -------- | --- |
 | 列車 | train  |
 | 飛行機 | plane  |
 | 船 | ship  |
 
 **都道府県**

 | 都道府県 | 都道府県コード |
 | -------- | -------------- |
 | 北海道 | 1 | 
 | 青森県 | 2 | 
 | 岩手県 | 3 | 
 | 宮城県 | 4 | 
 | 秋田県 | 5 | 
 | 山形県 | 6 | 
 | 福島県 | 7 | 
 | 茨城県 | 8 | 
 | 栃木県 | 9 | 
 | 群馬県 | 10 | 
 | 埼玉県 | 11 | 
 | 千葉県 | 12 | 
 | 東京都 | 13 | 
 | 神奈川県 | 14 | 
 | 新潟県 | 15 | 
 | 富山県 | 16 | 
 | 石川県 | 17 | 
 | 福井県 | 18 | 
 | 山梨県 | 19 | 
 | 長野県 | 20 | 
 | 岐阜県 | 21 | 
 | 静岡県 | 22 | 
 | 愛知県 | 23 | 
 | 三重県 | 24 | 
 | 滋賀県 | 25 | 
 | 京都府 | 26 | 
 |  大阪府 | 27 | 
 | 兵庫県 | 28 | 
 | 奈良県 | 29 | 
 | 和歌山県 | 30 | 
 | 鳥取県 | 31 | 
 | 島根県 | 32 | 
 | 岡山県 | 33 | 
 | 広島県 | 34 | 
 | 山口県 | 35 | 
 | 徳島県 | 36 | 
 | 香川県 | 37 | 
 | 愛媛県 | 38 | 
 | 高知県 | 39 | 
 | 福岡県 | 40 | 
 |  佐賀県 | 41 | 
 | 長崎県 | 42 | 
 | 熊本県 | 43 | 
 | 大分県 | 44 | 
 | 宮崎県 | 45 | 
 | 鹿児島県 | 46 | 
 | 沖縄県 | 47 | 

 * **サンプルコード**

	    public GameObject ews_go;
	    private EkispertWebService ews;

	    // Use this for initialization
	    void Start()
	    {
	        ews = ews_go.GetComponent<EkispertWebService>();
	    }

	    // Update is called once per frame
	    void Update()
	    {
	        if (ews.IsSuccess)
	        {
	    	    string[] stationList = ews.ResultList;
	        }
	    }
