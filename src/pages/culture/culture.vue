<template>
  <view class="page">
    <view class="page-header">
      <view class="page-title-row">
        <text class="icon">🏮</text>
        <text>多民族节日 · 习俗文化</text>
      </view>
      <text class="page-title">节日习俗图鉴</text>
      <text class="page-subtitle">按日期探索不同的节日智慧</text>
    </view>

    <view class="content">
      <view class="panel">
        <view class="panel-header">
          <view class="panel-title">
            <text>习俗日历</text>
            <text class="panel-title-pill">按日期发现节日</text>
          </view>
        </view>

        <text class="panel-desc">
          支持农历与公历的节日换算。橙色点为传统节日，绿色点为二十四节气。对多日节日仅标注首日。点击带点的日期或下方标签，可查看详细习俗内容。
        </text>

        <view class="month-bar">
          <view class="month-arrow-btn" @tap="changeMonth(-1)">‹</view>
          <view class="month-main-wrap" @tap="openYearMonthPicker">
            <text class="month-main">{{ currentYear }}年 {{ currentMonth + 1 }}月</text>
            <text class="month-main-hint">点击选择</text>
          </view>
          <view class="month-arrow-btn" @tap="changeMonth(1)">›</view>
        </view>

        <view v-if="showYearMonthPicker" class="year-month-mask" @tap="closeYearMonthPicker">
          <view class="year-month-popup" @tap.stop>
            <view class="year-month-popup-title">选择年月</view>
            <picker
              mode="multiSelector"
              :range="yearMonthRange"
              :value="yearMonthPickerValue"
              @change="onYearMonthPickerChange"
              @columnchange="onYearMonthColumnChange"
            >
              <view class="year-month-picker-trigger">
                {{ pickerYear }}年 {{ pickerMonth }}月
              </view>
            </picker>
            <view class="year-month-popup-actions">
              <view class="year-month-btn cancel" @tap="closeYearMonthPicker">取消</view>
              <view class="year-month-btn confirm" @tap="confirmYearMonth">确定</view>
            </view>
          </view>
        </view>

        <view class="calendar-grid">
          <view
            v-for="w in weeks"
            :key="w"
            class="calendar-header-cell"
          >
            <text>{{ w }}</text>
          </view>

          <view
            v-for="(cell, index) in calendarCells"
            :key="index"
            class="calendar-cell"
            :class="{
              empty: !cell.day,
              'has-festival': cell.day && cell.festivals.length > 0 && !cell.festivals.some(isFestivalSolarTerm),
              'has-solar-term': cell.day && cell.festivals.some(isFestivalSolarTerm),
              active: cell.day && cell.day === activeDay
            }"
            @tap="cell.day && cell.festivals.length > 0 && onDayTap(cell)"
          >
            <text v-if="cell.day">{{ cell.day }}</text>
          </view>
        </view>

        <view class="panel-hint">
          <text class="panel-hint-badge">提示</text>
          <view class="panel-hint-legends">
            <view class="panel-hint-legend">
              <view class="legend-dot legend-dot-festival" />
              <text>节日</text>
            </view>
            <view class="panel-hint-legend">
              <view class="legend-dot legend-dot-solar" />
              <text>节气</text>
            </view>
          </view>
        </view>

        <view class="festival-list">
          <view
            v-for="f in monthFestivals"
            :key="f.id"
            class="festival-chip"
            :class="{
              'festival-chip-solar': f.isSolarTerm,
              active:
                activeDay === f.date.getDate() &&
                selectedFestival &&
                selectedFestival.name === f.name
            }"
            @tap="onFestivalChipTap(f)"
          >
            <view class="festival-chip-dot" :class="{ 'chip-dot-solar': f.isSolarTerm }" />
            <text>{{ f.date.getDate() }}日 · {{ f.name }}</text>
          </view>
        </view>
      </view>

      <view class="detail-panel" id="detailContainer">
        <view v-if="!selectedFestival" class="detail-inner">
          <view class="empty-state">
            <text class="empty-state-icon">📅</text>
            <text class="empty-state-title">请选择一个节日</text>
            <text class="empty-state-desc">
              在日历中点击带橙色点（节日）或绿色点（节气）的日期，或直接点选下方标签，即可查看详细习俗内容。
            </text>
          </view>
        </view>

        <view v-else class="detail-inner" :class="{ 'detail-inner-solar': selectedFestival.isSolarTerm }">
          <view class="detail-festival-name">
            <text class="icon">{{ selectedFestival.isSolarTerm ? '🌿' : '✨' }}</text>
            <text>{{ selectedFestival.name }}</text>
            <view v-if="selectedFestival.isSolarTerm" class="detail-badge-solar">节气</view>
          </view>

          <view class="detail-meta-row">
            <view class="detail-meta-item">
              <text class="detail-meta-label">时间</text>
              <text>
                {{ currentYear }}年{{ selectedFestival.date.getMonth() + 1 }}月{{ selectedFestival.date.getDate() }}日
              </text>
            </view>
            <view class="detail-meta-item">
              <text class="detail-meta-label">农历 / 规则</text>
              <text>{{ selectedFestival.originalDate }}</text>
            </view>
          </view>

          <scroll-view scroll-y class="detail-body">
            <view v-if="selectedFestival.mergedList && selectedFestival.mergedList.length">
              <view
                v-for="(seg, idx) in selectedFestival.mergedList"
                :key="idx"
                class="detail-desc-seg"
              >
                <text class="detail-desc-ethnic">{{ seg.ethnic }}：</text>
                <text class="detail-desc-text">{{ seg.desc }}</text>
              </view>
            </view>
            <view v-else>
              <text class="detail-desc-text">{{ selectedFestival.desc }}</text>
            </view>
          </scroll-view>

          <view class="detail-footer">
            <view class="detail-footer-left">
              <view class="detail-dot" />
              <text>节日信息仅作民俗文化展示使用。</text>
            </view>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { Lunar, Solar } from 'lunar-javascript'

type RawTuple = [string, string, string, string]

interface Festival {
  id: string
  date: Date
  ethnic: string
  name: string
  desc: string
  originalDate: string
  originalEthnic?: string
  isMerged?: boolean
  mergedList?: { ethnic: string; desc: string }[]
  isSolarTerm?: boolean
}

const CHINESE_NUM: Record<string, number> = {
  正: 1, 一: 1, 二: 2, 三: 3, 四: 4, 五: 5, 六: 6,
  七: 7, 八: 8, 九: 9, 十: 10, 十一: 11, 十二: 12, 冬: 11, 腊: 12
}

const DAY_MAP: Record<string, number> = {
  初一: 1, 初二: 2, 初三: 3, 初四: 4, 初五: 5, 初六: 6, 初七: 7, 初八: 8, 初九: 9, 初十: 10,
  十一: 11, 十二: 12, 十三: 13, 十四: 14, 十五: 15, 十六: 16, 十七: 17, 十八: 18, 十九: 19, 二十: 20,
  廿一: 21, 廿二: 22, 廿三: 23, 廿四: 24, 廿五: 25, 廿六: 26, 廿七: 27, 廿八: 28, 廿九: 29, 三十: 30
}

const JIEQI_LIST = [
  '立春', '雨水', '惊蛰', '春分', '清明', '谷雨', '立夏', '小满', '芒种', '夏至', '小暑', '大暑',
  '立秋', '处暑', '白露', '秋分', '寒露', '霜降', '立冬', '小雪', '大雪', '冬至', '小寒', '大寒'
]

// 统一按策划文案整理的节日 / 节气数据
const CURATED_DATA: RawTuple[] = [
  // 一、春 · 节气篇
  ['通用', '立春', '节气', '立春（2月4日）：源于古人对春季的祭祀与农耕启动的判断，“立”为“开始”之意，天气开始回暖，万物渐次复苏，古人视其为春季开端，也是春耕备耕的信号。'],
  ['通用', '雨水', '节气', '雨水（2月18日）：以物候与降水变化命名，此时太阳到达黄经 330°，气温回升，降雪减少，降雨增多，春雨滋润大地，利于草木萌动，古人通过此节气判断灌溉时机与作物萌芽情况。'],
  ['通用', '惊蛰', '节气', '惊蛰（3月5日）：古称“启蛰”，因避汉景帝刘启名讳而改。“蛰”指昆虫蛰伏越冬，此时太阳到达黄经 345°，气温升高，春雷乍动，惊醒蛰伏的虫兽，同时地下冻土解冻，适合春耕播种。'],
  ['通用', '春分', '节气', '春分（3月20日）：天文意义上的节气，太阳到达黄经 0°，直射赤道，昼夜平分（“分”为“平分”之意）。此时南北半球昼夜等长，气温适中，是作物生长的关键期，古人也将其作为祭祀春神、祈求丰收的节点。'],
  ['通用', '清明', '节气', '清明（4月5日）：兼具天文与物候属性，太阳到达黄经 15°，天气晴朗，草木繁茂，空气清新（“清明”即由此而来）。最初与寒食节相连，后逐渐融合，成为祭祖扫墓、踏青迎春的重要节气。清明节兼具自然与人文双重内涵，既是二十四节气之一，也是传统祭祖节日，核心习俗有扫墓祭祖、踏青郊游，既缅怀先辈，也感受春日生机，是传承孝道与亲近自然的节日。'],
  ['通用', '谷雨', '节气', '谷雨（4月20日）：兼具天文与物候属性，太阳到达黄经 15°，天气晴朗，草木繁茂，空气清新（“清明”即由此而来）。最初与寒食节相连，后逐渐融合，成为祭祖扫墓、踏青迎春的重要节气。'],
  // 一、春 · 传统文化节日
  ['通用', '北小年', '农历腊月二十三', '北小年日期源于古代“官三民四”的规矩，“官三”指官家在腊月二十三祭灶。传说这天是灶王爷上天述职的日子，需用糖瓜粘住灶王爷的嘴，让他多为自家美言。北方作为历代政治中心，沿用了官家祭灶日期，同时衍生出除尘习俗，寓意送走晦气、整洁迎新年。'],
  ['通用', '南小年', '农历腊月二十四', '南小年定在腊月二十四，对应“官三民四”中的“民四”，即普通百姓推迟一天祭灶。古代南方百姓地位低于官家，便将祭灶日延后，且南方水系发达，船家还曾有腊月二十五祭灶的习俗。核心习俗仍是祭灶祈福，搭配除尘、准备年俗好物，逐渐形成独特的南方小年传统。'],
  ['通用', '春节', '农历正月初一', '春节是中华民族最隆重的传统佳节，起源于上古“岁首祈岁”仪式，相传与“驱年兽”传说相关。汉武帝时确立农历正月初一为岁首，核心是辞旧迎新、阖家团圆，习俗有贴春联、守岁、拜年、吃年夜饭等，是全家团聚祈福的重要时刻。'],
  ['通用', '元宵节', '农历正月十五', '元宵节源于汉代“平吕”庆功之举，汉文帝将正月十五定为节日，允许百姓张灯欢庆。因正月十五是新年首个月圆夜，“宵”指夜晚，故得名。习俗有赏花灯、猜灯谜、吃元宵，兼具团圆寓意与狂欢氛围。'],
  ['通用', '三八妇女节', '公历3月8日', '三八妇女节是纪念女性解放与权益的节日，源于1909年美国芝加哥女性罢工游行。1975年联合国正式确立3月8日为国际妇女节，如今成为致敬女性、倡导性别平等的日子，各地会举办各类关爱女性的活动。'],
  ['通用', '植树节', '公历3月12日', '植树节旨在倡导植树造林、美化环境，1928年我国将3月12日定为植树节，以纪念孙中山先生逝世日。1979年正式确立该日期并沿用至今，核心是增强全民环保意识，通过植树行动推动生态保护，助力绿色发展。'],

  // 二、夏 · 节气篇
  ['通用', '立夏', '节气', '立夏（5月5日）：与立春对应，“立”为开始，太阳到达黄经 45°，气温显著升高，草木繁盛，农作物进入生长旺季，古人视其为夏季开端，也是夏收作物管理的重要节点。'],
  ['通用', '小满', '节气', '小满（5月21日）：以物候变化命名，“满”指谷物籽粒开始饱满但尚未成熟（非指雨水满盈）。此时太阳到达黄经 60°，北方小麦灌浆饱满，南方水稻开始插秧，标志着作物进入快速生长期。'],
  ['通用', '芒种', '节气', '芒种（6月5日）：“芒”指有芒作物（如小麦、大麦），“种”指播种，此时太阳到达黄经 75°，北方正值麦收（“芒种忙，麦上场”），南方则忙于播种晚稻，是一年中农事最繁忙的节气。'],
  ['通用', '夏至', '节气', '夏至（6月21日）：天文意义上的节气，太阳到达黄经 90°，直射北回归线，北半球昼最长、夜最短（“至”为“极致”之意）。此时气温高，作物生长旺盛，但也是伏旱、暴雨等灾害的多发期，古人会举行祭神仪式祈求平安。'],
  ['通用', '小暑', '节气', '小暑（7月7日）：“暑”为炎热，“小”指炎热程度尚浅，此时太阳到达黄经 105°，气温升高，进入初伏阶段，草木茂盛，蝉鸣始起，古人开始做好防暑、抗旱准备。'],
  ['通用', '大暑', '节气', '大暑（7月23日）：一年中最热的节气，太阳到达黄经 120°，正值中伏和末伏，气温最高，降雨集中，农作物生长速度最快，但也容易遭受旱涝、台风等灾害，古人有饮凉茶、晒伏姜等消暑习俗。'],
  // 二、夏 · 传统节日
  ['通用', '劳动节', '公历5月1日', '劳动节又称“五一国际劳动节”，源于1886年美国芝加哥工人争取八小时工作制的罢工运动。1889年第二国际将5月1日定为国际劳动节，旨在纪念劳动者的奋斗与贡献。如今，人们会通过休假、劳动主题活动等方式，致敬各行各业的劳动者。'],
  ['通用', '母亲节', '公历5月第二个星期日', '母亲节起源于美国，1914年美国正式将5月第二个星期日定为母亲节。该节日承载着对母亲的感恩与祝福，是弘扬母爱、珍视亲情的重要日子。常见习俗有赠送康乃馨、亲手制作礼物、陪伴母亲等，表达对母亲的养育之恩。'],
  ['通用', '儿童节', '公历6月1日', '儿童节又称“国际儿童节”，1949年国际民主妇女联合会将6月1日定为儿童节，以悼念利迪策惨案中遇难的儿童，保障全世界儿童的权利。节日核心是关爱儿童成长，各地学校、家庭会举办文艺表演、趣味游戏等活动，让儿童感受快乐与关怀。'],
  ['通用', '端午节', '农历五月初五', '端午节源于对屈原的缅怀，传说屈原投汨罗江后，百姓划船打捞、投粽子喂鱼虾保护其遗体，逐渐形成节日习俗。作为国家级非遗，其核心习俗有吃粽子、赛龙舟、挂艾草、佩香囊等，兼具纪念先贤与驱邪避瘟的民俗内涵。'],
  ['通用', '父亲节', '公历6月第三个星期日', '父亲节源于美国，旨在感恩父亲的付出与守护，1972年美国正式确立6月第三个星期日为父亲节。节日习俗多为赠送礼物、陪伴父亲，通过实际行动表达对父亲的敬爱，与母亲节相辅相成，传承亲情文化。'],
  ['通用', '建党节', '公历7月1日', '建党节是纪念中国共产党成立的节日，1921年7月中国共产党第一次全国代表大会召开，1941年党中央正式将7月1日定为建党节。节日核心是缅怀党的奋斗历程、弘扬党的精神，各地会举办党史学习、红色主题活动等，传承红色基因。'],
  ['通用', '建军节', '公历8月1日', '建军节又称“中国人民解放军建军纪念日”，源于1927年的南昌起义，这次起义标志着中国共产党独立领导武装力量的开始。1933年党中央将8月1日定为建军节，旨在纪念人民军队的诞生与发展，致敬军人的守护与奉献。'],

  // 三、秋 · 节气篇
  ['通用', '立秋', '节气', '立秋（8月7日）：与立春、立夏对应，“立”为开始，太阳到达黄经 135°，气温逐渐下降，草木开始结果，古人视其为秋季开端，也是秋收作物管理的关键节点，有“立秋贴秋膘”的民俗。'],
  ['通用', '处暑', '节气', '处暑（8月23日）：“处”为“终止、躲藏”之意，此时太阳到达黄经 150°，炎热的暑天即将结束，气温逐渐下降，昼夜温差增大，北方开始秋收，南方则忙于晚稻的田间管理。'],
  ['通用', '白露', '节气', '白露（9月7日）：以物候现象命名，此时太阳到达黄经 165°，气温降低，夜间水汽凝结在草木上形成白露，标志着天气转凉，古人认为此时是收获的前奏，也是候鸟开始南迁的时节。'],
  ['通用', '秋分', '节气', '秋分（9月23日）：与春分对应，太阳到达黄经 180°，直射赤道，昼夜再次平分。此时气温适中，五谷丰登，是秋收的黄金时期，古人有“秋分祭月”的习俗（后演变为中秋节的核心习俗）。'],
  ['通用', '寒露', '节气', '寒露（10月8日）：以气温变化命名，“寒”指寒冷，此时太阳到达黄经 195°，气温进一步下降，露水带有寒意，北方开始出现霜冻，农作物逐渐成熟，古人开始准备冬储物资。'],
  ['通用', '霜降', '节气', '霜降（10月23日）：以物候现象命名，此时太阳到达黄经 210°，气温降至0℃以下，水汽凝结为霜，标志着天气由凉转寒。霜期对农作物影响较大，古人会采取防霜措施，同时也是收获晚熟作物的最后时机。'],
  // 三、秋 · 传统文化节日
  ['通用', '七夕节', '农历七月初七', '七夕节（农历七月初七）：七夕节源于牛郎织女的爱情传说，是中国传统的“情人节”。古代女子会在这晚进行“乞巧”活动，祈求心灵手巧、婚姻美满。如今，人们多以赠送礼物、陪伴爱人等方式，传承这份浪漫的民俗文化内涵。'],
  ['通用', '教师节', '公历9月10日', '教师节旨在致敬教师的辛勤付出与育人贡献，1985年我国正式将9月10日定为教师节。节日核心是弘扬尊师重教的传统美德，学生和家长常通过赠送贺卡、表达祝福等方式，向教师传递感恩之情。'],
  ['通用', '中秋节', '农历八月十五', '中秋节（农历八月十五）：中秋节是中华民族重要的团圆节日，因八月十五是秋季正中、月亮最圆而得名，源于上古祭月祈福习俗。核心习俗有赏月、吃月饼、家人团聚，承载着“花好月圆人团圆”的美好期盼，是传承亲情的重要载体。'],
  ['通用', '国庆节', '公历10月1日', '国庆节（10月1日）：国庆节是纪念中华人民共和国成立的节日，1949年10月1日新中国成立，此后每年10月1日被定为国庆节。节日核心是缅怀国家发展历程、增强民族凝聚力，各地会举办升旗仪式、主题庆祝活动等，彰显家国情怀。'],
  ['通用', '重阳节', '农历九月初九', '重阳节（农历九月初九）：重阳节因“九九”与“久久”谐音，寓意长寿，源于上古祭天祭祖习俗。核心习俗有登高远眺、赏菊花、插茱萸、敬老祈福，如今更凸显“敬老爱老”的内涵，是传承孝道文化的重要节日。'],

  // 四、冬 · 节气篇
  ['通用', '立冬', '节气', '立冬（11月7日）：与立春、立夏、立秋对应，“立”为开始，太阳到达黄经 225°，气温显著下降，草木凋零，动物开始冬眠，古人视其为冬季开端，也是冬储、冬耕的启动节点。'],
  ['通用', '小雪', '节气', '小雪（11月22日）：以降水形式变化命名，此时太阳到达黄经 240°，气温降低，降雨转为降雪，但雪量较小（“小”指雪量少），北方开始封冻，南方则进入少雨季节，古人开始腌制腊肉、储存蔬菜。'],
  ['通用', '大雪', '节气', '大雪（12月7日）：此时太阳到达黄经 255°，气温更低，降雪概率增大，雪量也可能更大，北方大地银装素裹，河流封冻，南方则可能出现冻雨，古人有“瑞雪兆丰年”的说法，视大雪为来年丰收的预兆。'],
  ['通用', '冬至', '节气', '冬至（12月22日）：天文意义上的节气，太阳到达黄经 270°，直射南回归线，北半球昼最短、夜最长。此时气温最低，进入数九寒天，古人认为冬至是“阴极之至，阳气始生”的转折点，有祭祖、吃饺子（北方）或汤圆（南方）的习俗。'],
  ['通用', '小寒', '节气', '小寒（1月5日）：“寒”为寒冷，“小”指寒冷程度尚浅（实际小寒常比大寒更冷），此时太阳到达黄经 285°，正值数九寒天的“三九”前后，气温极低，古人注重防寒保暖，同时开始筹备春节。'],
  ['通用', '大寒', '节气', '大寒（1月20日）：一年中最冷的节气之一，太阳到达黄经 300°，正值数九寒天的“四九”“五九”，气温极低，风雪交加，古人会举行各种祭祀活动，同时也是春节前的最后一个节气，为过年做最后的准备。'],
  // 四、冬 · 传统节日
  ['通用', '腊八节', '农历腊月初八', '腊八节：人们会围炉煮茶、制作黏土画（冰箱贴）、做三菜（泡菜、酸菜、咸菜）、糖葫芦、花糕，举办书画比赛，并熬制香浓的腊八粥，在热闹与温暖中感受辞旧迎新的年味。'],

  // 特别加入的少数民族传统节日（15个新节日，全动态支持）
  ['少数民族传统节日', '皮里克节（油烛节）', '2026年公历2月2日-2月3日（伊斯兰历1447年8月14日-15日）', '少数民族传统节日。\n制作专属油烛在家中点燃祈福，前往墓地诵经点灯悼念逝去的亲人，以寄思念、祈阖家平安，传递对先人的缅怀与敬意。'],
  ['少数民族传统节日', '肖贡巴哈尔节', '2026年公历3月20日-3月21日（春分前后）', '少数民族传统节日。\n打扫房屋、备办美食，举行祈福仪式驱邪纳吉，走亲访友互致新年祝福，举办赛马、叼羊、歌舞等活动，祈求新年平安顺遂、人畜兴旺。'],
  ['少数民族传统节日', '诺鲁孜节（纳吾鲁孜节）', '2026年公历3月21日（春分当天）', '少数民族传统节日。\n熬制寓意五谷丰登的诺鲁孜粥，打扫房屋、换上新衣，围着篝火唱歌跳舞，举办各类竞技活动，辞旧迎新，祈求新的一年平安兴旺、阖家幸福。'],
  ['少数民族传统节日', '肉孜节（开斋节）', '2026年公历3月21日（伊斯兰历1447年10月1日，日期随新月观测略有浮动）', '少数民族传统节日。\n沐浴更衣前往清真寺参加会礼，走亲访友、全家团圆，制作特色美食，互相祝福，施舍济贫，满是团圆、感恩与喜庆的氛围。'],
  ['少数民族传统节日', '泼水节', '2026年公历4月13日-15日（傣历新年，日期随傣历略有调整）', '少数民族传统节日。\n举行盛大巡游、赛龙舟、放孔明灯等活动，相互泼洒吉祥之水，洗去过往不顺、迎接新岁安康，赶摆市集、制作特色美食，伴随歌舞表演，氛围热烈喜庆。'],
  ['少数民族传统节日', '三月三', '2026年公历4月21日（农历三月初三）', '少数民族传统节日。\n煮五色糯米饭等特色美食，对山歌、抛绣球、跳竹竿舞，部分地区会举行祭祖仪式、钻木取火等活动，祈福纳祥、欢庆佳节，是全民参与的文化盛典。'],
  ['少数民族传统节日', '古尔邦节（宰牲节）', '2026年公历5月27日（伊斯兰历1447年12月10日，日期随新月观测略有浮动）', '少数民族传统节日。\n沐浴净身前往清真寺参加会礼，按习俗宰牲，将肉食分为自用、馈赠亲友、接济贫困三份，走亲访友、阖家团圆，游坟诵经缅怀先人，载歌载舞，传递感恩与分享的美好理念。'],
  ['少数民族传统节日', '西迁节', '2026年公历6月3日', '少数民族传统节日。\n齐聚一堂举办歌舞、射箭、摔跤等文体活动，摆上丰盛家宴阖家团聚，讲述先辈的历史故事，传承家国情怀与坚韧精神，互致祝福，氛围庄重又热闹。'],
  ['少数民族传统节日', '马奶节', '2026年公历6月中下旬（传统区间6月15日-6月30日，随牧业生产节奏略有调整）', '少数民族传统节日。\n酿制新的马奶，备办各类特色美食，举办集体宴席，唱歌跳舞，开展赛马、叼羊等竞技活动，庆祝牧业丰收，祈求牲畜兴旺、草原安宁。'],
  ['少数民族传统节日', '那达慕大会', '2026年公历7月-8月（传统区间7月15日-8月15日，水草丰美时举办）', '少数民族传统节日。\n举办赛马、摔跤、射箭等经典竞技赛事，搭起帐篷、摆上特色美食，唱歌跳舞、开展物资交流，是兼具竞技、娱乐、社交的盛大全民活动，氛围热烈喜庆。'],
  ['少数民族传统节日', '火把节', '2026年公历8月10日左右（农历六月二十四，各地略有微调）', '少数民族传统节日。\n宰牛杀羊、备办特色美食，白天举办赛马、斗牛、摔跤等竞技活动，夜晚点燃万支火把巡游，围着篝火载歌载舞，祈福驱邪、庆祝丰收，被称作“东方狂欢节”。'],
  ['少数民族传统节日', '圣纪节', '2026年公历8月27日左右（伊斯兰历1448年3月12日，日期随新月观测略有浮动）', '少数民族传统节日。\n沐浴净身前往清真寺参加会礼，诵经祈福，讲述先贤的故事、传承仁爱友善的美德，举办集体宴席、行善济贫，氛围庄重又祥和。'],
  ['少数民族传统节日', '雪顿节', '2026年公历8月29日左右（藏历六月三十，日期随藏历调整）', '少数民族传统节日。\n前往寺院观看展佛仪式，观赏藏戏表演，全家到郊外林卡搭帐篷、摆酥油茶、青稞酒等特色饮食，歌舞游玩、欢聚一堂，祈求平安顺遂。'],
  ['少数民族传统节日', '望果节', '2026年公历9月中下旬（秋收前，随各地农耕秋收时间调整）', '少数民族传统节日。\n身着盛装绕着农田转田祈福，举着青稞穗、彩旗进行巡游，举办赛马、射箭、歌舞等活动，摆上丰收美食欢庆，祈盼五谷丰登、秋收顺遂。'],
  ['少数民族传统节日', '祖吾尔节', '2026年公历9月15日-10月15日（秋收时节，随秋收进度略有调整）', '少数民族传统节日。\n备好丰收的各类美食，举办集体聚餐、歌舞活动，感念一年的农耕辛劳，庆祝丰收的喜悦，祈求来年风调雨顺、五谷丰登。']
]

function parseChineseDateStr(str: string) {
  // 支持解析农历及藏历
  const match = str.match(/(?:农历|藏历)(正|一|二|三|四|五|六|七|八|九|十|十一|十二|冬|腊)月(初一|初二|初三|初四|初五|初六|初七|初八|初九|初十|十一|十二|十三|十四|十五|十六|十七|十八|十九|二十|廿一|廿二|廿三|廿四|廿五|廿六|廿七|廿八|廿九|三十)/)
  if (!match) return null
  const mStr = match[1]
  const dStr = match[2]
  const m = CHINESE_NUM[mStr] || parseInt(mStr, 10)
  const d = DAY_MAP[dStr]
  if (!m || !d) return null
  return { m, d }
}

// === 核心：手动封装 公历转伊斯兰历（回历）的动态算法 ===
function gregorianToHijri(dateObj: Date) {
  try {
    const formatter = new Intl.DateTimeFormat('en-US-u-ca-islamic-umalqura', {
      timeZone: 'UTC',
      month: 'numeric',
      day: 'numeric'
    });
    const utcDate = new Date(Date.UTC(dateObj.getFullYear(), dateObj.getMonth(), dateObj.getDate()));
    const parts = formatter.formatToParts(utcDate);
    let m = 0, d = 0;
    for (let p of parts) {
      if (p.type === 'month') m = parseInt(p.value, 10);
      if (p.type === 'day') d = parseInt(p.value, 10);
    }
    if (!isNaN(m) && !isNaN(d) && m > 0 && d > 0) return { hMonth: m, hDay: d };
  } catch (e) {
  }

  // 降级兜底：标准 Kuwaiti 历法数学算法推算
  let y = dateObj.getFullYear();
  let m = dateObj.getMonth() + 1;
  let d = dateObj.getDate();
  if (m < 3) {
      y -= 1;
      m += 12;
  }
  let a = Math.floor(y / 100);
  let b = 2 - a + Math.floor(a / 4);
  let jd = Math.floor(365.25 * (y + 4716)) + Math.floor(30.6001 * (m + 1)) + d + b - 1524;
  
  let z = jd - 1948439; 
  let cyc = Math.floor(z / 10631);
  z = z - 10631 * cyc;
  let j = Math.floor((z - 0.1335) / 354.36667);
  z = z - Math.floor(j * 354.36667 + 0.1335);
  let im = Math.floor((z + 28.5001) / 29.5);
  if (im === 13) im = 12;
  let id = Math.floor(z - Math.floor(29.5001 * im - 29));
  return { hMonth: im, hDay: id };
}

function getHijriMapForYear(year: number) {
  const map = new Map<string, Date[]>()
  const start = new Date(year, 0, 1)
  const end = new Date(year, 11, 31)
  
  for (let d = new Date(start); d <= end; d.setDate(d.getDate() + 1)) {
    const { hMonth, hDay } = gregorianToHijri(d)
    const key = `${hMonth}-${hDay}`
    if (!map.has(key)) map.set(key, [])
    map.get(key)!.push(new Date(d))
  }
  return map
}

function createFestivalObj(
  solarOrDate: any,
  ethnic: string,
  name: string,
  desc: string,
  originalDate: string,
  isSolarTerm: boolean = false
): Festival {
  let finalDate: Date;
  if (solarOrDate instanceof Date) {
    finalDate = solarOrDate;
  } else {
    finalDate = new Date(solarOrDate.getYear(), solarOrDate.getMonth() - 1, solarOrDate.getDay());
  }

  return {
    date: finalDate,
    ethnic,
    name,
    desc,
    originalDate,
    id: Math.random().toString(36).substr(2, 9),
    isSolarTerm
  }
}

function getNthWeekdayOfMonth(year: number, month: number, weekday: number, nth: number): Date | null {
  const firstDay = new Date(year, month - 1, 1)
  const offset = (7 + weekday - firstDay.getDay()) % 7
  const day = 1 + offset + (nth - 1) * 7
  const result = new Date(year, month - 1, day)
  if (result.getMonth() !== month - 1) return null
  return result
}

function getJieQiMapForYear(year: number) {
  const map = new Map<string, Date>()
  let d = new Date(year, 0, 1)
  while (d.getFullYear() === year) {
    const solar = Solar.fromYmd(d.getFullYear(), d.getMonth() + 1, d.getDate())
    const lunar = solar.getLunar()
    const jq = lunar.getJieQi()
    if (jq) {
      map.set(jq, new Date(d))
    }
    d.setDate(d.getDate() + 1)
  }
  return map
}

function getFestivalsForYear(year: number): Festival[] {
  const rawList: Festival[] = []
  
  const jieqiMap = getJieQiMapForYear(year)
  const hijriMap = getHijriMapForYear(year) 

  CURATED_DATA.forEach((item) => {
    const [ethnic, name, dateStr, desc] = item

    let dateObj: Date | null = null
    let exactJieQiName = ''

    // 严谨校验纯节气判断
    if (dateStr === '节气') {
       exactJieQiName = name;
       if (name.includes('清明')) exactJieQiName = '清明'
       else if (name.includes('冬至')) exactJieQiName = '冬至'
    }

    // 处理纯节气
    if (exactJieQiName && jieqiMap.has(exactJieQiName)) {
      dateObj = new Date(jieqiMap.get(exactJieQiName)!)
    } 
    // 规则 1：根据春分动态计算的少数民族节日（如诺鲁孜节、肖贡巴哈尔节）
    else if (dateStr.includes('春分') && jieqiMap.has('春分')) {
      dateObj = new Date(jieqiMap.get('春分')!);
    }
    // 规则 2：根据伊斯兰历计算的节日
    else if (dateStr.includes('伊斯兰历')) {
      const hMatch = dateStr.match(/伊斯兰历.*?(\d+)月(\d+)日/)
      if (hMatch) {
        const hm = parseInt(hMatch[1], 10)
        const hd = parseInt(hMatch[2], 10)
        const possibleDates = hijriMap.get(`${hm}-${hd}`)
        if (possibleDates && possibleDates.length > 0) {
          dateObj = new Date(possibleDates[0]);
        }
      }
    } 
    // 规则 3：根据农历及藏历规则计算的节日
    else if (dateStr.includes('农历') || dateStr.includes('藏历')) {
      const lunarDate = parseChineseDateStr(dateStr)
      if (lunarDate) {
        try {
          const l1 = Lunar.fromYmd(year, lunarDate.m, lunarDate.d)
          const s1 = l1.getSolar()
          if (s1.getYear() === year) {
             dateObj = new Date(s1.getYear(), s1.getMonth() - 1, s1.getDay());
          } else {
             const l2 = Lunar.fromYmd(year - 1, lunarDate.m, lunarDate.d)
             const s2 = l2.getSolar()
             if (s2.getYear() === year) dateObj = new Date(s2.getYear(), s2.getMonth() - 1, s2.getDay());
          }
        } catch (e) {
        }
      }
    } 

    // 规则 4：兜底公历固定时间及区间
    if (!dateObj && dateStr.includes('公历')) {
      const nthWeekMatch = dateStr.match(/公历(\d+)月(第二个|第三个)星期(日)/)
      if (nthWeekMatch) {
        const monthNum = parseInt(nthWeekMatch[1], 10)
        const nthStr = nthWeekMatch[2]
        const nth = nthStr === '第二个' ? 2 : 3
        const d = getNthWeekdayOfMonth(year, monthNum, 0, nth)
        if (d) dateObj = d
      } else {
        const rangeMatch = dateStr.match(/区间(\d+)月(\d+)日/);
        if (rangeMatch) {
           dateObj = new Date(year, parseInt(rangeMatch[1], 10) - 1, parseInt(rangeMatch[2], 10));
        } else {
           const gMatch = dateStr.match(/公历(\d+)月(\d+)日/);
           if (gMatch) {
             dateObj = new Date(year, parseInt(gMatch[1], 10) - 1, parseInt(gMatch[2], 10));
           } else {
             const lateMatch = dateStr.match(/公历(\d+)月中下旬/);
             if (lateMatch) {
               dateObj = new Date(year, parseInt(lateMatch[1], 10) - 1, 15);
             } else if (dateStr.match(/公历(\d+)月-(\d+)月/)) {
               const mMatch = dateStr.match(/公历(\d+)月-(\d+)月/);
               dateObj = new Date(year, parseInt(mMatch[1], 10) - 1, 15);
             }
           }
        }
      }
    }

    if (dateObj) {
      // 对文本里面的特定年份做动态年份漂移和日期重构
      let finalOriginalDate = exactJieQiName 
        ? `二十四节气：${dateObj.getFullYear()}年${dateObj.getMonth() + 1}月${dateObj.getDate()}日` 
        : dateStr;

      if (!exactJieQiName) {
        finalOriginalDate = finalOriginalDate.replace(/20\d\d年/, `${year}年`);
        
        // 动态改写文案中依赖其他历法浮动的“公历X月X日”部分（如：春分、伊斯兰历、农历节日）
        // 这里精准限制正则只吃掉公历日期相关的后缀，绝对不触碰“（”
        if (dateStr.includes('春分') || dateStr.includes('伊斯兰历') || dateStr.includes('农历') || dateStr.includes('藏历') || dateStr.includes('傣历')) {
          const m = dateObj.getMonth() + 1;
          const d = dateObj.getDate();
          finalOriginalDate = finalOriginalDate.replace(/公历\d+月\d+日(?:[-~]\d+月?\d+日|左右)?/, `公历${m}月${d}日`);
        }
      }

      rawList.push(createFestivalObj(
        dateObj, 
        ethnic, 
        name, 
        desc, 
        finalOriginalDate, 
        !!exactJieQiName
      ))
    }
  })

  const mergedMap = new Map<string, Festival>()

  rawList.forEach((item) => {
    const dateKey = `${item.date.getFullYear()}-${item.date.getMonth()}-${item.date.getDate()}`
    const uniqueKey = `${dateKey}_${item.name}`

    if (mergedMap.has(uniqueKey)) {
      const existing = mergedMap.get(uniqueKey)!

      if (!existing.ethnic.includes(item.ethnic)) {
        existing.ethnic += `、${item.ethnic}`
      }

      if (!existing.isMerged) {
        const oldEthnic = existing.originalEthnic || existing.ethnic.split('、')[0]
        existing.mergedList = [{ ethnic: oldEthnic, desc: existing.desc }]
        existing.isMerged = true
      }

      existing.mergedList!.push({ ethnic: item.ethnic, desc: item.desc })
    } else {
      item.originalEthnic = item.ethnic
      mergedMap.set(uniqueKey, item)
    }
  })

  return Array.from(mergedMap.values()).sort((a, b) => a.date.getTime() - b.date.getTime())
}

const currentYear = ref(2026)
const currentMonth = ref(1)
const allFestivals = ref<Festival[]>([])
const selectedFestival = ref<Festival | null>(null)
const activeDay = ref<number | null>(null)

const showYearMonthPicker = ref(false)
const YEAR_LIST = Array.from({ length: 26 }, (_, i) => 2010 + i)
const MONTH_LIST = Array.from({ length: 12 }, (_, i) => i + 1)
const pickerYear = ref(2026)
const pickerMonth = ref(2)
const yearMonthPickerValue = ref<[number, number]>([16, 1])

const yearMonthRange = [YEAR_LIST, MONTH_LIST]

function openYearMonthPicker() {
  pickerYear.value = currentYear.value
  pickerMonth.value = currentMonth.value + 1
  yearMonthPickerValue.value = [
    YEAR_LIST.indexOf(currentYear.value) >= 0 ? YEAR_LIST.indexOf(currentYear.value) : 16,
    currentMonth.value
  ]
  showYearMonthPicker.value = true
}

function closeYearMonthPicker() {
  showYearMonthPicker.value = false
}

function onYearMonthPickerChange(e: { detail: { value: number[] } }) {
  const [yi, mi] = e.detail.value
  pickerYear.value = YEAR_LIST[yi]
  pickerMonth.value = MONTH_LIST[mi]
  yearMonthPickerValue.value = [yi, mi]
}

function onYearMonthColumnChange(e: { detail: { column: number; value: number } }) {
  const col = e.detail.column
  const val = e.detail.value
  const [yi, mi] = yearMonthPickerValue.value
  if (col === 0) {
    pickerYear.value = YEAR_LIST[val]
    yearMonthPickerValue.value = [val, mi]
  } else {
    pickerMonth.value = MONTH_LIST[val]
    yearMonthPickerValue.value = [yi, val]
  }
}

function confirmYearMonth() {
  currentYear.value = pickerYear.value
  currentMonth.value = pickerMonth.value - 1
  refreshFestivals()
  selectedFestival.value = null
  activeDay.value = null
  closeYearMonthPicker()
}

const weeks = ['日', '一', '二', '三', '四', '五', '六']

const monthFestivals = computed(() =>
  allFestivals.value.filter(
    (f) =>
      f.date.getFullYear() === currentYear.value && f.date.getMonth() === currentMonth.value
  )
)

const daysInMonth = computed(
  () => new Date(currentYear.value, currentMonth.value + 1, 0).getDate()
)

const startDay = computed(
  () => new Date(currentYear.value, currentMonth.value, 1).getDay()
)

const calendarCells = computed(() => {
  const cells: { day?: number; festivals: Festival[] }[] = []

  for (let i = 0; i < startDay.value; i++) {
    cells.push({ festivals: [] })
  }

  for (let d = 1; d <= daysInMonth.value; d++) {
    const fds = monthFestivals.value.filter((f) => f.date.getDate() === d)
    cells.push({ day: d, festivals: fds })
  }

  return cells
})

function isFestivalSolarTerm(f: Festival): boolean {
  return !!f.isSolarTerm
}

function refreshFestivals() {
  allFestivals.value = getFestivalsForYear(currentYear.value)
}

function changeMonth(delta: number) {
  let month = currentMonth.value + delta
  let year = currentYear.value

  if (month > 11) {
    month = 0
    year++
  } else if (month < 0) {
    month = 11
    year--
  }

  currentYear.value = year
  currentMonth.value = month
  refreshFestivals()

  selectedFestival.value = null
  activeDay.value = null
}

function selectFestival(f: Festival) {
  selectedFestival.value = f
  activeDay.value = f.date.getDate()

  // #ifdef MP-WEIXIN || H5
  uni.pageScrollTo({
    selector: '#detailContainer',
    duration: 300
  })
  // #endif
}

function onDayTap(cell: { day?: number; festivals: Festival[] }) {
  if (!cell.day || !cell.festivals.length) return
  selectFestival(cell.festivals[0])
}

function onFestivalChipTap(f: Festival) {
  selectFestival(f)
}

onMounted(() => {
  refreshFestivals()

  const demo = allFestivals.value.find(
    (f) =>
      f.name === '春节' &&
      f.date.getFullYear() === 2026 &&
      f.date.getMonth() === 1 &&
      f.date.getDate() === 17
  )
  if (demo) {
    currentYear.value = 2026
    currentMonth.value = 1
    selectFestival(demo)
  }
})
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding: 20rpx 16rpx 32rpx;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 16rpx;
  background: radial-gradient(circle at top, #ffe1d4 0, rgba(255, 225, 212, 0.6) 22%, transparent 55%),
    linear-gradient(180deg, #fdf7f0 0, #fef8f2 40%, #fdf7f0 100%);
  color: #2c1810;
  font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

.page-header {
  text-align: center;
  margin-bottom: 8rpx;
  position: relative;
  padding-top: 4rpx;
}

.page-header::before {
  content: '';
  position: absolute;
  left: 50%;
  top: 0;
  transform: translateX(-50%);
  width: 320rpx;
  height: 12rpx;
  border-radius: 999px;
  background: linear-gradient(90deg, #c41e3a, #f3b343);
  opacity: 0.75;
}

.page-title-row {
  display: inline-flex;
  align-items: center;
  gap: 8rpx;
  padding: 12rpx 28rpx;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.88);
  border: 1px solid rgba(255, 183, 146, 0.6);
  margin-bottom: 20rpx;
  font-size: 24rpx;
  color: #8c1229;
  box-shadow: 0 8rpx 24rpx rgba(196, 30, 58, 0.12);
}

.page-title-row .icon {
  font-size: 28rpx;
}

.page-title {
  font-size: 34rpx;
  font-weight: 700;
  letter-spacing: 0.06em;
  margin-bottom: 4rpx;
  display: block;
}

.page-subtitle {
  font-size: 26rpx;
  color: #7a665b;
}

.content {
  display: flex;
  flex-direction: row;
  gap: 22rpx;
  margin-top: 20rpx;
}

@media screen and (max-width: 750px) {
  .content {
    flex-direction: column;
  }
}

.panel {
  flex: 11;
  background: rgba(255, 255, 255, 0.98);
  border-radius: 36rpx;
  box-shadow: 0 20rpx 70rpx rgba(0, 0, 0, 0.06);
  padding: 32rpx 32rpx 36rpx;
  border: 1px solid rgba(255, 255, 255, 0.9);
  position: relative;
  overflow: hidden;
}

.panel::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  right: 0;
  bottom: 0;
  background: radial-gradient(circle at -10% -10%, rgba(243, 179, 67, 0.25), transparent 55%),
    radial-gradient(circle at 110% 110%, rgba(196, 30, 58, 0.12), transparent 60%);
  opacity: 0.75;
  pointer-events: none;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20rpx;
}

.panel-title {
  font-size: 30rpx;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 16rpx;
  color: #8c1229;
}

.panel-title-pill {
  font-size: 22rpx;
  padding: 4rpx 16rpx;
  border-radius: 999px;
  background: rgba(255, 244, 236, 0.98);
  border: 1px solid rgba(234, 216, 196, 0.9);
  color: #7a665b;
}

.panel-desc {
  font-size: 24rpx;
  color: #7a665b;
  line-height: 1.6;
  margin-bottom: 16rpx;
  display: block;
}

.month-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: rgba(255, 249, 244, 0.98);
  border-radius: 999px;
  padding: 8rpx 20rpx;
  margin-bottom: 24rpx;
  border: 1px solid rgba(234, 216, 196, 0.9);
  font-size: 26rpx;
  color: #7a665b;
}

.month-main {
  font-weight: 600;
  color: #8c1229;
  min-width: 200rpx;
  text-align: center;
}

.month-arrow-btn {
  width: 52rpx;
  height: 52rpx;
  border-radius: 999px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 32rpx;
  color: #7a665b;
  transition: all 0.2s;
}

.month-arrow-btn:active {
  background: rgba(250, 219, 200, 0.9);
  color: #8c1229;
}

.month-main-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-width: 200rpx;
  padding: 4rpx 12rpx;
}

.month-main-wrap .month-main {
  min-width: auto;
}

.month-main-hint {
  font-size: 20rpx;
  color: #b8a99a;
  margin-top: 2rpx;
}

.year-month-mask {
  position: fixed;
  left: 0;
  top: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.45);
  z-index: 1000;
  display: flex;
  align-items: flex-end;
  justify-content: center;
}

.year-month-popup {
  width: 100%;
  max-width: 750rpx;
  background: #fff;
  border-radius: 32rpx 32rpx 0 0;
  padding: 32rpx 32rpx calc(32rpx + env(safe-area-inset-bottom));
  box-shadow: 0 -16rpx 48rpx rgba(0, 0, 0, 0.08);
}

.year-month-popup-title {
  font-size: 30rpx;
  font-weight: 600;
  color: #8c1229;
  text-align: center;
  margin-bottom: 24rpx;
}

.year-month-picker-trigger {
  padding: 24rpx;
  background: rgba(255, 249, 244, 0.98);
  border: 1px solid rgba(234, 216, 196, 0.9);
  border-radius: 16rpx;
  font-size: 28rpx;
  color: #8c1229;
  text-align: center;
  margin-bottom: 24rpx;
}

.year-month-popup-actions {
  display: flex;
  gap: 24rpx;
}

.year-month-btn {
  flex: 1;
  padding: 24rpx;
  border-radius: 999px;
  font-size: 28rpx;
  font-weight: 500;
  text-align: center;
}

.year-month-btn.cancel {
  background: rgba(244, 244, 244, 0.98);
  color: #7a665b;
}

.year-month-btn.confirm {
  background: linear-gradient(135deg, #c41e3a, #f3b343);
  color: #fff;
  box-shadow: 0 8rpx 24rpx rgba(196, 30, 58, 0.25);
}

.year-month-btn:active {
  opacity: 0.9;
}

.calendar-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  column-gap: 12rpx;
  row-gap: 12rpx;
  margin-bottom: 16rpx;
  font-size: 22rpx;
}

.calendar-header-cell {
  text-align: center;
  padding: 8rpx 0 12rpx;
  color: #7a665b;
  font-weight: 600;
  font-size: 24rpx;
}

.calendar-cell {
  position: relative;
  border-radius: 20rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #7a665b;
  background: rgba(255, 255, 255, 0.85);
  border: 1px solid transparent;
  padding: 20rpx 0;
  font-size: 26rpx;
}

.calendar-cell.empty {
  background: transparent;
  border-color: transparent;
}

.calendar-cell.has-festival {
  background: #fff0f1;
  border-color: rgba(196, 30, 58, 0.18);
  color: #8c1229;
  font-weight: 600;
  box-shadow: 0 4rpx 12rpx rgba(196, 30, 58, 0.08);
}

.calendar-cell.has-festival::after {
  content: '';
  position: absolute;
  bottom: 8rpx;
  width: 12rpx;
  height: 12rpx;
  border-radius: 50%;
  background: #f3b343;
}

.calendar-cell.has-solar-term {
  background: #e8f5e9;
  border-color: rgba(56, 142, 60, 0.25);
  color: #1b5e20;
  font-weight: 600;
  box-shadow: 0 4rpx 12rpx rgba(76, 175, 80, 0.12);
}

.calendar-cell.has-solar-term::after {
  content: '';
  position: absolute;
  bottom: 8rpx;
  width: 12rpx;
  height: 12rpx;
  border-radius: 50%;
  background: #4caf50;
}

.calendar-cell.active {
  background: linear-gradient(135deg, #c41e3a, #f3b343);
  color: #fff;
  box-shadow: 0 12rpx 28rpx rgba(196, 30, 58, 0.35);
  border: none;
}

.calendar-cell.active::after {
  background: #fff;
}

.calendar-cell.has-solar-term.active {
  background: linear-gradient(135deg, #2e7d32, #66bb6a);
  box-shadow: 0 12rpx 28rpx rgba(76, 175, 80, 0.35);
}

.panel-hint {
  margin-top: 16rpx;
  font-size: 22rpx;
  text-align: center;
  color: #7a665b;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
  gap: 12rpx;
}

.panel-hint-badge {
  font-size: 22rpx;
  padding: 2rpx 12rpx;
  border-radius: 999px;
  border: 1px solid rgba(234, 216, 196, 0.9);
  background: rgba(255, 255, 255, 0.9);
}

.panel-hint-legends {
  display: flex;
  align-items: center;
  gap: 20rpx;
}

.panel-hint-legend {
  display: flex;
  align-items: center;
  gap: 8rpx;
  font-size: 22rpx;
  color: #7a665b;
}

.legend-dot {
  width: 12rpx;
  height: 12rpx;
  border-radius: 50%;
}

.legend-dot-festival {
  background: #f3b343;
}

.legend-dot-solar {
  background: #4caf50;
}

.festival-list {
  margin-top: 20rpx;
  padding-top: 20rpx;
  border-top: 1px dashed rgba(216, 190, 163, 0.85);
  display: flex;
  flex-wrap: wrap;
  gap: 16rpx;
}

.festival-chip {
  display: inline-flex;
  align-items: center;
  gap: 10rpx;
  padding: 10rpx 20rpx;
  border-radius: 999px;
  background: #fff7ee;
  color: #7a665b;
  font-size: 24rpx;
  border: 1px solid rgba(234, 216, 196, 0.9);
}

.festival-chip-dot {
  width: 12rpx;
  height: 12rpx;
  border-radius: 50%;
  background: #c41e3a;
}

.chip-dot-solar {
  background: #4caf50;
}

.festival-chip.festival-chip-solar {
  background: #e8f5e9;
  border-color: rgba(76, 175, 80, 0.3);
  color: #1b5e20;
}

.festival-chip.festival-chip-solar .festival-chip-dot {
  background: #4caf50;
}

.festival-chip:active {
  background: #fff2e8;
}

.festival-chip.festival-chip-solar:active {
  background: #c8e6c9;
}

.festival-chip.active {
  background: linear-gradient(135deg, #fff0f1, #fff7dd);
  border-color: #c41e3a;
  color: #8c1229;
  font-weight: 500;
  box-shadow: 0 12rpx 28rpx rgba(196, 30, 58, 0.25);
}

.festival-chip.festival-chip-solar.active {
  background: linear-gradient(135deg, #e8f5e9, #c8e6c9);
  border-color: #4caf50;
  color: #1b5e20;
  box-shadow: 0 12rpx 28rpx rgba(76, 175, 80, 0.25);
}

.detail-panel {
  flex: 15;
}

.detail-inner {
  border-radius: 32rpx;
  background: radial-gradient(circle at 0% 0%, rgba(243, 179, 67, 0.22), transparent 55%),
    radial-gradient(circle at 120% 110%, rgba(196, 30, 58, 0.2), transparent 60%),
    linear-gradient(145deg, rgba(255, 244, 235, 0.96), rgba(255, 255, 255, 0.96));
  box-shadow: 0 20rpx 60rpx rgba(0, 0, 0, 0.06);
  padding: 24rpx 24rpx 20rpx;
  border: 1px solid rgba(255, 255, 255, 0.9);
  display: flex;
  flex-direction: column;
  gap: 16rpx;
  position: relative;
  overflow: hidden;
  width: 100%;
  box-sizing: border-box;
}

.detail-inner::after {
  content: '';
  position: absolute;
  width: 300rpx;
  height: 300rpx;
  border-radius: 50%;
  border: 1px dashed rgba(255, 255, 255, 0.7);
  right: -100rpx;
  bottom: -80rpx;
  pointer-events: none;
}

.detail-inner.detail-inner-solar::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  right: 0;
  bottom: 0;
  background: radial-gradient(circle at 0% 0%, rgba(76, 175, 80, 0.12), transparent 50%);
  pointer-events: none;
}

.detail-tag-row {
  display: flex;
  flex-wrap: wrap;
  gap: 12rpx;
  align-items: center;
}

.detail-tag-label {
  font-size: 24rpx;
  color: #7a665b;
}

.detail-tag {
  font-size: 24rpx;
  padding: 6rpx 18rpx;
  border-radius: 999px;
  background: rgba(255, 237, 220, 0.94);
  color: #8c1229;
  border: 1px solid rgba(234, 216, 196, 0.95);
}

.detail-festival-name {
  font-size: 30rpx;
  font-weight: 700;
  margin-top: 10rpx;
  color: #8c1229;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 16rpx;
}

.detail-festival-name .icon {
  font-size: 32rpx;
}

.detail-badge-solar {
  font-size: 20rpx;
  padding: 4rpx 16rpx;
  border-radius: 999px;
  background: linear-gradient(135deg, #4caf50, #66bb6a);
  color: #fff;
  font-weight: 500;
}

.detail-tag.detail-tag-solar {
  background: rgba(232, 245, 233, 0.94);
  color: #1b5e20;
  border-color: rgba(76, 175, 80, 0.4);
}

.detail-meta-row {
  font-size: 24rpx;
  color: #7a665b;
  display: flex;
  flex-wrap: wrap;
  gap: 16rpx 32rpx;
  margin-top: 4rpx;
  margin-bottom: 12rpx;
  padding-bottom: 12rpx;
  border-bottom: 1px dashed rgba(0, 0, 0, 0.08);
}

.detail-meta-item {
  display: flex;
  align-items: center;
  gap: 8rpx;
}

.detail-meta-label {
  font-weight: 600;
}

.detail-body {
  background: rgba(255, 255, 255, 0.92);
  border-radius: 16rpx;
  padding: 24rpx;
  font-size: 26rpx;
  line-height: 1.6;
  color: #2c1810;
  border: 1px dashed rgba(226, 200, 170, 0.9);
  width: 100%;
  box-sizing: border-box;
}

.detail-desc-seg + .detail-desc-seg {
  margin-top: 12rpx;
}

.detail-desc-ethnic {
  font-weight: 600;
  color: #8c1229;
}

.detail-desc-text {
  color: #2c1810;
  white-space: pre-wrap;
}

.detail-footer {
  margin-top: 8rpx;
  display: flex;
  justify-content: space-between;
  gap: 16rpx;
  flex-wrap: wrap;
  align-items: center;
  font-size: 22rpx;
  color: #7a665b;
}

.detail-footer-left {
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.detail-dot {
  width: 10rpx;
  height: 10rpx;
  border-radius: 50%;
  background: #f3b343;
}

.empty-state {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12rpx;
  text-align: center;
  color: #7a665b;
}

.empty-state-icon {
  font-size: 60rpx;
  margin-bottom: 8rpx;
}

.empty-state-title {
  font-size: 30rpx;
  margin-bottom: 4rpx;
}

.empty-state-desc {
  font-size: 24rpx;
  line-height: 1.5;
  padding: 0 40rpx;
}

@media screen and (max-width: 750px) {
  .page {
    padding: 24rpx 20rpx 40rpx;
    padding-bottom: calc(40rpx + env(safe-area-inset-bottom));
    min-height: 100vh;
  }

  .content {
    gap: 24rpx;
  }

  .panel {
    padding: 24rpx 20rpx 24rpx;
  }

  .month-arrow-btn {
    min-width: 64rpx;
    min-height: 64rpx;
  }

  .calendar-cell {
    padding: 12rpx 0;
    min-height: 64rpx;
  }

  .festival-chip {
    padding: 10rpx 24rpx;
    min-height: auto;
  }

  .detail-inner {
    padding: 20rpx;
    min-height: auto;
  }

  .detail-body {
    padding: 20rpx;
  }

  .festival-list {
    gap: 16rpx;
  }

  .panel-hint-legends {
    gap: 24rpx;
  }
}

@media screen and (max-width: 500px) {
  .page-title {
    font-size: 30rpx;
  }

  .calendar-grid {
    column-gap: 8rpx;
    row-gap: 8rpx;
  }

  .calendar-cell {
    font-size: 24rpx;
    padding: 14rpx 0;
    min-height: 64rpx;
  }
}
</style>