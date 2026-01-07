<template>
  <div class="dashboard-container">
    <!-- 页面标题 + 整体说明 + 数据筛选控件 -->
    <div class="page-header">
      <h1>中国各省份GDP数据可视化分析</h1>
      <p class="subtitle">2023年中国省级行政区GDP（亿元）统计</p>
      <div class="data-note">
        <i class="icon-note">📌</i> 数据说明：本页面GDP数值为模拟参考值，统计口径为省级行政区地区生产总值（现价），包含全国34个省级行政区（含台湾、香港、澳门）。
      </div>
      <!-- 新增：数据视图筛选 -->
      <div class="view-filter">
        <span class="filter-label">数据视图：</span>
        <button
          class="filter-btn"
          :class="{ active: currentView === 'total' }"
          @click="switchView('total')"
        >
          GDP总量
        </button>
        <button
          class="filter-btn"
          :class="{ active: currentView === 'perCapita' }"
          @click="switchView('perCapita')"
        >
          人均GDP
        </button>
      </div>
    </div>

    <!-- 主图表：GDP着色地图 + 地图解读 -->
    <div class="main-chart-card">
      <div class="chart-title">中国各省份{{ currentView === 'total' ? 'GDP总量' : '人均GDP' }}分布</div>
      <div class="chart-desc">
        颜色越深代表{{ currentView === 'total' ? 'GDP总量' : '人均GDP' }}越高，可通过鼠标滚轮缩放地图、拖拽移动视角；
        <span class="interactive-tip">点击省份可查看该省份详细数据，联动下方图表更新</span>。
      </div>
      <div ref="mapRef" class="map-chart"></div>
      <!-- 新增：选中省份详情卡片 -->
      <div class="province-detail-card" v-if="selectedProvince">
        <div class="detail-title">{{ selectedProvince.name }} 详细数据</div>
        <div class="detail-grid">
          <div class="detail-item">
            <div class="detail-label">GDP总量</div>
            <div class="detail-value">{{ selectedProvince.value.toLocaleString() }} 亿元</div>
          </div>
          <div class="detail-item">
            <div class="detail-label">人均GDP</div>
            <div class="detail-value">{{ selectedProvince.perCapita.toFixed(2) }} 万元</div>
          </div>
          <div class="detail-item">
            <div class="detail-label">所属区域</div>
            <div class="detail-value">{{ selectedProvince.region }}</div>
          </div>
          <div class="detail-item">
            <div class="detail-label">同比增速</div>
            <div class="detail-value">{{ selectedProvince.growth }}%</div>
          </div>
        </div>
        <button class="close-detail-btn" @click="selectedProvince = null">关闭</button>
      </div>
    </div>

    <!-- 辅助图表区域：扩展为两行 -->
    <!-- 第一行：总量统计 + TOP10 + 区域占比 -->
    <div class="sub-charts-container row-1">
      <!-- 辅助1：GDP总量/人均统计卡片 -->
      <div class="stat-card">
        <div class="stat-title">全国{{ currentView === 'total' ? 'GDP总量' : '人均GDP均值' }}总览</div>
        <div class="stat-value">{{ currentView === 'total' ? totalGdp.toLocaleString() : perCapitaAvg.toFixed(2) }} {{ currentView === 'total' ? '亿元' : '万元' }}</div>
        <div class="stat-desc">{{ currentView === 'total' ? '全国34个省级行政区合计' : '全国34个省级行政区均值' }}</div>
        <div class="stat-note">{{ currentView === 'total' ? '数据为各省份数值累加，未扣除重复统计部分' : '人均GDP=GDP总量/常住人口（模拟数据）' }}</div>
      </div>

      <!-- 辅助2：TOP10省份柱状图 -->
      <div class="sub-chart-card">
        <div class="chart-title">
          {{ currentView === 'total' ? 'GDP总量' : '人均GDP' }} TOP10省份
          <!-- 新增：图表交互按钮 -->
          <button class="chart-action-btn" @click="sortTop10('asc')">升序</button>
          <button class="chart-action-btn" @click="sortTop10('desc')">降序</button>
        </div>
        <div class="chart-desc">
          按{{ currentView === 'total' ? 'GDP总量' : '人均GDP' }}排序，前10省份{{ currentView === 'total' ? 'GDP合计占全国总量的' : '人均GDP均值高于全国的' }}{{ currentView === 'total' ? top10Ratio : perCapitaTop10Ratio }}%，华东、华南省份占主导。
        </div>
        <div ref="barRef" class="bar-chart"></div>
      </div>

      <!-- 辅助3：七大区域GDP占比饼图 -->
      <div class="sub-chart-card">
        <div class="chart-title">七大区域{{ currentView === 'total' ? 'GDP总量' : '人均GDP均值' }}占比</div>
        <div class="chart-desc">
          区域划分依据：
          <span class="region-tag">华东</span>（沪苏浙皖闽赣鲁台）、
          <span class="region-tag">华南</span>（粤桂琼港澳）、
          <span class="region-tag">华北</span>（京津冀晋蒙）、
          <span class="region-tag">华中</span>（豫鄂湘）、
          <span class="region-tag">西南</span>（川渝云贵藏）、
          <span class="region-tag">西北</span>（陕甘青宁新）、
          <span class="region-tag">东北</span>（辽吉黑）。
          <br/><span class="interactive-tip">点击饼图区域，可筛选TOP10图表仅显示该区域省份</span>。
        </div>
        <div ref="pieRef" class="pie-chart"></div>
      </div>
    </div>

    <!-- 第二行：新增图表 - 增速排行 + 同比增长率折线图 -->
    <div class="sub-charts-container row-2">
      <!-- 新增：GDP增速排行横向柱状图 -->
      <div class="sub-chart-card full-width">
        <div class="chart-title">各省份GDP同比增速排行</div>
        <div class="chart-desc">
          增速为2023年相对2022年的同比增长率，正值为增长，负值为下降；
          <span class="interactive-tip">鼠标悬浮可查看具体增速数值，点击可高亮对应省份</span>。
        </div>
        <div ref="growthBarRef" class="growth-bar-chart"></div>
      </div>

      <!-- 新增：重点省份GDP同比增长率折线图 -->
      <div class="sub-chart-card full-width">
        <div class="chart-title">重点省份近5年GDP同比增长率趋势</div>
        <div class="chart-desc">
          选取GDP总量TOP5省份（粤苏鲁浙豫）展示2019-2023年增速趋势，反映经济增长稳定性；
          <span class="interactive-tip">点击图例可隐藏/显示对应省份数据</span>。
        </div>
        <div ref="trendLineRef" class="trend-line-chart"></div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed, watch } from 'vue'
import * as echarts from 'echarts'
import chinaJson from '@/assets/map/china.json'

// ===================== 核心数据（新增人均GDP、增速、常住人口、近5年增速） =====================
const gdpData = [
  {
    name: '北京', value: 41610.9, region: '华北', population: 2184.3,
    growth: 5.2, perCapita: 41610.9/2184.3*10,
    trend: [6.1, 1.2, 4.8, 3.5, 5.2]
  },
  {
    name: '上海', value: 44652.8, region: '华东', population: 2487.1,
    growth: 5.0, perCapita: 44652.8/2487.1*10,
    trend: [5.9, -0.7, 4.1, 2.8, 5.0]
  },
  {
    name: '广东', value: 129118.6, region: '华南', population: 12656.8,
    growth: 5.8, perCapita: 129118.6/12656.8*10,
    trend: [6.2, 2.3, 8.0, 4.8, 5.8]
  },
  {
    name: '江苏', value: 128223.6, region: '华东', population: 8515.0,
    growth: 5.6, perCapita: 128223.6/8515.0*10,
    trend: [6.1, 3.7, 8.6, 4.6, 5.6]
  },
  {
    name: '山东', value: 87435.1, region: '华东', population: 10162.7,
    growth: 5.5, perCapita: 87435.1/10162.7*10,
    trend: [5.5, 3.6, 8.3, 4.2, 5.5]
  },
  {
    name: '浙江', value: 77715.4, region: '华东', population: 6577.0,
    growth: 5.7, perCapita: 77715.4/6577.0*10,
    trend: [6.8, 3.6, 8.5, 4.5, 5.7]
  },
  {
    name: '河南', value: 61345.1, region: '华中', population: 9872.0,
    growth: 5.3, perCapita: 61345.1/9872.0*10,
    trend: [5.3, 1.3, 6.3, 3.1, 5.3]
  },
  {
    name: '四川', value: 56749.8, region: '西南', population: 8374.0,
    growth: 5.4, perCapita: 56749.8/8374.0*10,
    trend: [7.5, 3.8, 8.2, 2.9, 5.4]
  },
  {
    name: '湖北', value: 53734.9, region: '华中', population: 5844.0,
    growth: 5.6, perCapita: 53734.9/5844.0*10,
    trend: [7.5, -5.0, 12.9, 4.3, 5.6]
  },
  {
    name: '湖南', value: 48670.4, region: '华中', population: 6604.0,
    growth: 5.1, perCapita: 48670.4/6604.0*10,
    trend: [7.6, 3.8, 7.7, 4.5, 5.1]
  },
  {
    name: '福建', value: 53109.8, region: '华东', population: 4187.0,
    growth: 5.9, perCapita: 53109.8/4187.0*10,
    trend: [7.6, 3.3, 8.0, 4.7, 5.9]
  },
  {
    name: '安徽', value: 45045.1, region: '华东', population: 6127.0,
    growth: 5.8, perCapita: 45045.1/6127.0*10,
    trend: [7.5, 3.9, 8.3, 4.1, 5.8]
  },
  {
    name: '河北', value: 42370.4, region: '华北', population: 7393.0,
    growth: 4.8, perCapita: 42370.4/7393.0*10,
    trend: [6.8, 3.9, 6.5, 3.8, 4.8]
  },
  {
    name: '陕西', value: 32772.6, region: '西北', population: 3956.0,
    growth: 5.0, perCapita: 32772.6/3956.0*10,
    trend: [6.0, 2.2, 6.5, 4.3, 5.0]
  },
  {
    name: '江西', value: 32074.7, region: '华东', population: 4527.0,
    growth: 5.1, perCapita: 32074.7/4527.0*10,
    trend: [8.0, 3.8, 8.8, 4.7, 5.1]
  },
  {
    name: '重庆', value: 29129.0, region: '西南', population: 3213.3,
    growth: 5.2, perCapita: 29129.0/3213.3*10,
    trend: [6.3, 3.9, 8.3, 2.6, 5.2]
  },
  {
    name: '辽宁', value: 28975.1, region: '东北', population: 4197.0,
    growth: 4.7, perCapita: 28975.1/4197.0*10,
    trend: [5.5, 0.6, 5.8, 2.1, 4.7]
  },
  {
    name: '云南', value: 28954.2, region: '西南', population: 4693.0,
    growth: 5.0, perCapita: 28954.2/4693.0*10,
    trend: [8.1, 4.0, 7.3, 4.3, 5.0]
  },
  {
    name: '广西', value: 26300.8, region: '华南', population: 5490.0,
    growth: 4.9, perCapita: 26300.8/5490.0*10,
    trend: [6.0, 3.7, 7.5, 2.9, 4.9]
  },
  {
    name: '贵州', value: 20694.9, region: '西南', population: 3856.0,
    growth: 5.1, perCapita: 20694.9/3856.0*10,
    trend: [7.1, 4.5, 8.1, 1.2, 5.1]
  },
  {
    name: '山西', value: 25642.5, region: '华北', population: 3481.3,
    growth: 4.5, perCapita: 25642.5/3481.3*10,
    trend: [6.2, 3.6, 9.1, 4.4, 4.5]
  },
  {
    name: '内蒙古', value: 23159.0, region: '华北', population: 2401.1,
    growth: 4.2, perCapita: 23159.0/2401.1*10,
    trend: [5.2, 0.2, 6.3, 4.2, 4.2]
  },
  {
    name: '天津', value: 16311.3, region: '华北', population: 1363.0,
    growth: 4.3, perCapita: 16311.3/1363.0*10,
    trend: [4.8, 1.5, 6.6, 1.0, 4.3]
  },
  {
    name: '黑龙江', value: 15901.0, region: '东北', population: 3099.0,
    growth: 4.0, perCapita: 15901.0/3099.0*10,
    trend: [4.2, 1.0, 6.1, 2.7, 4.0]
  },
  {
    name: '吉林', value: 13070.2, region: '东北', population: 2347.6,
    growth: 4.1, perCapita: 13070.2/2347.6*10,
    trend: [3.0, -0.7, 6.6, 2.2, 4.1]
  },
  {
    name: '甘肃', value: 11201.6, region: '西北', population: 2492.0,
    growth: 4.5, perCapita: 11201.6/2492.0*10,
    trend: [6.2, 3.9, 6.9, 4.5, 4.5]
  },
  {
    name: '海南', value: 6818.2, region: '华南', population: 1046.6,
    growth: 6.0, perCapita: 6818.2/1046.6*10,
    trend: [5.8, 3.5, 11.2, 0.2, 6.0]
  },
  {
    name: '青海', value: 3610.1, region: '西北', population: 595.0,
    growth: 4.8, perCapita: 3610.1/595.0*10,
    trend: [6.3, 2.1, 5.7, 2.3, 4.8]
  },
  {
    name: '宁夏', value: 5069.5, region: '西北', population: 728.0,
    growth: 5.2, perCapita: 5069.5/728.0*10,
    trend: [6.5, 3.9, 6.7, 4.0, 5.2]
  },
  {
    name: '西藏', value: 2132.6, region: '西南', population: 364.0,
    growth: 6.1, perCapita: 2132.6/364.0*10,
    trend: [8.1, 7.8, 6.7, 1.1, 6.1]
  },
  {
    name: '新疆', value: 17741.3, region: '西北', population: 2589.0,
    growth: 5.1, perCapita: 17741.3/2589.0*10,
    trend: [6.2, 3.4, 7.0, 3.2, 5.1]
  },
  {
    name: '台湾', value: 76816.8, region: '华东', population: 2341.0,
    growth: 3.8, perCapita: 76816.8/2341.0*10,
    trend: [2.7, 3.4, 6.4, 2.4, 3.8]
  },
  {
    name: '香港', value: 28616.2, region: '华南', population: 741.3,
    growth: 3.2, perCapita: 28616.2/741.3*10,
    trend: [-1.2, -6.1, 6.4, -3.5, 3.2]
  },
  {
    name: '澳门', value: 1773.4, region: '华南', population: 67.0,
    growth: 2.8, perCapita: 1773.4/67.0*10,
    trend: [-4.7, -56.3, 58.7, -19.2, 2.8]
  }
]

// ===================== 响应式数据 =====================
// 1. 当前视图（GDP总量/人均GDP）
const currentView = ref('total')
// 2. 选中的省份
const selectedProvince = ref(null)
// 3. TOP10排序方式
const sortType = ref('desc')
// 4. 筛选的区域（饼图点击筛选）
const filterRegion = ref('all')

// ===================== 计算衍生数据 =====================
// 1. 全国GDP总量
const totalGdp = computed(() => {
  return gdpData.reduce((sum, item) => sum + item.value, 0).toFixed(1)
})

// 2. 全国人均GDP均值
const perCapitaAvg = computed(() => {
  const totalPopulation = gdpData.reduce((sum, item) => sum + item.population, 0)
  return (Number(totalGdp.value) / totalPopulation * 10).toFixed(2)
})

// 3. TOP10数据（支持总量/人均、排序、区域筛选）
const top10GdpData = computed(() => {
  let data = [...gdpData]
  // 区域筛选
  if (filterRegion.value !== 'all') {
    data = data.filter(item => item.region === filterRegion.value)
  }
  // 按总量/人均排序
  return data
    .sort((a, b) => {
      const valA = currentView.value === 'total' ? a.value : a.perCapita
      const valB = currentView.value === 'total' ? b.value : b.perCapita
      return sortType.value === 'desc' ? valB - valA : valA - valB
    })
    .slice(0, 10)
    .map(item => ({
      name: item.name,
      value: currentView.value === 'total' ? item.value : item.perCapita
    }))
})

// 4. TOP10占比（总量）
const top10Ratio = computed(() => {
  const top10Sum = top10GdpData.value.reduce((sum, item) => sum + item.value, 0)
  return (top10Sum / Number(totalGdp.value) * 100).toFixed(1)
})

// 5. TOP10人均GDP占比
const perCapitaTop10Ratio = computed(() => {
  const top10Avg = top10GdpData.value.reduce((sum, item) => sum + item.value, 0) / top10GdpData.value.length
  return (top10Avg / Number(perCapitaAvg.value) * 100).toFixed(1)
})

// 6. 区域数据汇总（支持总量/人均）
const regionGdpData = computed(() => {
  const regionMap = {
    华东: 0, 华北: 0, 华南: 0, 华中: 0,
    西南: 0, 西北: 0, 东北: 0
  }
  const regionPopulation = {
    华东: 0, 华北: 0, 华南: 0, 华中: 0,
    西南: 0, 西北: 0, 东北: 0
  }

  gdpData.forEach(item => {
    regionMap[item.region] += currentView.value === 'total' ? item.value : item.perCapita
    if (currentView.value === 'perCapita') {
      regionPopulation[item.region] += item.population
    }
  })

  return Object.entries(regionMap).map(([name, value]) => ({
    name,
    value: currentView.value === 'total' ? value.toFixed(1) : (value / regionPopulation[name] * 10).toFixed(2)
  }))
})

// 7. 增速排行数据（横向柱状图）
const growthData = computed(() => {
  return [...gdpData]
    .sort((a, b) => b.growth - a.growth)
    .slice(0, 15) // 取前15个
    .map(item => ({ name: item.name, value: item.growth }))
})

// 8. 近5年增速趋势数据（TOP5省份）
const trendData = computed(() => {
  const top5Provinces = ['广东', '江苏', '山东', '浙江', '河南']
  const years = ['2019', '2020', '2021', '2022', '2023']

  return top5Provinces.map(province => {
    const item = gdpData.find(i => i.name === province)
    return {
      name: province,
      type: 'line',
      data: item.trend
    }
  })
})

// ===================== ECharts实例引用 =====================
const mapRef = ref(null)    // 主地图
const barRef = ref(null)    // TOP10柱状图
const pieRef = ref(null)    // 区域占比饼图
const growthBarRef = ref(null) // 增速排行横向柱状图
const trendLineRef = ref(null) // 增速趋势折线图

let mapChart = null
let barChart = null
let pieChart = null
let growthBarChart = null
let trendLineChart = null

// ===================== 初始化图表 =====================
const initCharts = () => {
  // 1. 初始化主地图（GDP/人均GDP着色 + 点击互动）
  if (mapChart) mapChart.dispose()
  mapChart = echarts.init(mapRef.value)
  echarts.registerMap('china', { geoJSON: chinaJson })

  const mapMax = currentView.value === 'total' ? 130000 : 25 // 人均GDP最大值
  const mapMin = currentView.value === 'total' ? 0 : 2       // 人均GDP最小值

  const mapOption = {
    tooltip: {
      trigger: 'item',
      formatter: params => {
        const item = gdpData.find(i => i.name === params.name)
        return `${params.name}<br/>GDP总量：${item.value.toLocaleString()} 亿元<br/>人均GDP：${item.perCapita.toFixed(2)} 万元<br/>同比增速：${item.growth}%`
      },
      textStyle: { fontSize: 12 }
    },
    visualMap: {
      min: mapMin,
      max: mapMax,
      left: '5%',
      bottom: '5%',
      text: ['高', '低'],
      textStyle: { color: '#333', fontSize: 12 },
      calculable: true,
      inRange: {
        color: ['#e8f4f8', '#d6ecf5', '#b3d9e8', '#8fc5d9', '#66b1ca', '#339ebc', '#008aa0', '#00798c', '#006778']
      },
      itemWidth: 15,
      itemHeight: 120
    },
    geo: {
      map: 'china',
      roam: true,
      zoom: 1.1,
      label: {
        show: true,
        fontSize: 11,
        color: '#333'
      },
      emphasis: {
        label: { color: '#fff', fontSize: 12 },
        itemStyle: { areaColor: '#2f89cf' }
      },
      itemStyle: {
        areaColor: '#f5f7fa',
        borderColor: '#ccc',
        borderWidth: 0.8
      }
    },
    series: [
      {
        name: currentView.value === 'total' ? 'GDP总量' : '人均GDP',
        type: 'map',
        mapType: 'china',
        geoIndex: 0,
        data: gdpData.map(item => ({
          name: item.name,
          value: currentView.value === 'total' ? item.value : item.perCapita
        }))
      }
    ]
  }
  mapChart.setOption(mapOption)

  // 地图点击事件：选中省份，更新详情和联动图表
  mapChart.on('click', params => {
    const province = gdpData.find(item => item.name === params.name)
    selectedProvince.value = province
    // 重新渲染TOP10图表（可选：筛选该区域）
    filterRegion.value = province.region
    renderBarChart()
    renderPieChart()
  })

  // 2. 初始化TOP10柱状图
  renderBarChart()

  // 3. 初始化区域占比饼图 + 点击筛选
  renderPieChart()

  // 4. 初始化增速排行横向柱状图
  renderGrowthBarChart()

  // 5. 初始化增速趋势折线图
  renderTrendLineChart()

  // 监听窗口缩放
  window.addEventListener('resize', () => {
    mapChart.resize()
    barChart.resize()
    pieChart.resize()
    growthBarChart.resize()
    trendLineChart.resize()
  })
}

// ===================== 单独渲染各图表（便于联动更新） =====================
// 渲染TOP10柱状图
const renderBarChart = () => {
  if (barChart) barChart.dispose()
  barChart = echarts.init(barRef.value)

  const barOption = {
    tooltip: {
      trigger: 'axis',
      axisPointer: { type: 'shadow' },
      formatter: params => {
        const item = gdpData.find(i => i.name === params[0].name)
        return `${params[0].name}<br/>${currentView.value === 'total' ? 'GDP总量' : '人均GDP'}：${params[0].value.toLocaleString()} ${currentView.value === 'total' ? '亿元' : '万元'}<br/>同比增速：${item.growth}%`
      }
    },
    grid: {
      left: '5%',
      right: '5%',
      top: '15%',
      bottom: '5%',
      containLabel: true
    },
    xAxis: {
      type: 'category',
      data: top10GdpData.value.map(item => item.name),
      axisLabel: {
        fontSize: 11,
        color: '#666'
      },
      axisLine: { lineStyle: { color: '#e0e0e0' } }
    },
    yAxis: {
      type: 'value',
      name: currentView.value === 'total' ? 'GDP（亿元）' : '人均GDP（万元）',
      nameTextStyle: { color: '#666', fontSize: 11 },
      axisLabel: {
        fontSize: 10,
        color: '#666',
        formatter: '{value}'
      },
      axisLine: { lineStyle: { color: '#e0e0e0' } },
      splitLine: { lineStyle: { color: '#f0f0f0' } }
    },
    series: [
      {
        name: currentView.value === 'total' ? 'GDP总量' : '人均GDP',
        type: 'bar',
        data: top10GdpData.value.map(item => item.value),
        barWidth: '60%',
        itemStyle: {
          color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
            { offset: 0, color: '#409eff' },
            { offset: 1, color: '#66b1ff' }
          ])
        },
        emphasis: {
          itemStyle: { color: '#2f89cf' }
        }
      }
    ]
  }
  barChart.setOption(barOption)

  // 柱状图点击事件：选中省份
  barChart.on('click', params => {
    const province = gdpData.find(item => item.name === params.name)
    selectedProvince.value = province
  })
}

// 渲染区域占比饼图
const renderPieChart = () => {
  if (pieChart) pieChart.dispose()
  pieChart = echarts.init(pieRef.value)

  const pieOption = {
    tooltip: {
      trigger: 'item',
      formatter: params => {
        return `${params.name}<br/>${currentView.value === 'total' ? 'GDP总量' : '人均GDP均值'}：${params.value} ${currentView.value === 'total' ? '亿元' : '万元'}<br/>占比：${params.percent}%`
      }
    },
    legend: {
      orient: 'vertical',
      left: '5%',
      top: 'center',
      textStyle: { fontSize: 11, color: '#666' }
    },
    series: [
      {
        name: '区域GDP',
        type: 'pie',
        radius: ['40%', '70%'],
        center: ['60%', '50%'],
        data: regionGdpData.value,
        label: {
          show: true,
          position: 'outside',
          fontSize: 10,
          formatter: '{b}: {d}%'
        },
        labelLine: {
          length: 15,
          length2: 10,
          lineStyle: { color: '#999' }
        },
        itemStyle: {
          borderRadius: 4,
          borderColor: '#fff',
          borderWidth: 1
        },
        color: [
          '#409eff', '#67c23a', '#e6a23c', '#f56c6c',
          '#909399', '#722ed1', '#13c2c2'
        ]
      }
    ]
  }
  pieChart.setOption(pieOption)

  // 饼图点击事件：筛选区域
  pieChart.on('click', params => {
    filterRegion.value = params.name === filterRegion.value ? 'all' : params.name
    renderBarChart()
  })
}

// 渲染增速排行横向柱状图
const renderGrowthBarChart = () => {
  if (growthBarChart) growthBarChart.dispose()
  growthBarChart = echarts.init(growthBarRef.value)

  const growthBarOption = {
    tooltip: {
      trigger: 'axis',
      axisPointer: { type: 'shadow' },
      formatter: params => {
        const item = gdpData.find(i => i.name === params[0].name)
        return `${params[0].name}<br/>GDP同比增速：${params[0].value}%<br/>GDP总量：${item.value.toLocaleString()} 亿元`
      }
    },
    grid: {
      left: '15%',
      right: '5%',
      top: '10%',
      bottom: '5%',
      containLabel: true
    },
    xAxis: {
      type: 'value',
      name: '增速（%）',
      nameTextStyle: { color: '#666', fontSize: 11 },
      axisLabel: {
        fontSize: 10,
        color: '#666'
      },
      axisLine: { lineStyle: { color: '#e0e0e0' } },
      splitLine: { lineStyle: { color: '#f0f0f0' } }
    },
    yAxis: {
      type: 'category',
      data: growthData.value.map(item => item.name),
      axisLabel: {
        fontSize: 11,
        color: '#666'
      },
      axisLine: { lineStyle: { color: '#e0e0e0' } }
    },
    series: [
      {
        name: '同比增速',
        type: 'bar',
        data: growthData.value.map(item => item.value),
        barWidth: '70%',
        itemStyle: {
          color: params => {
            // 增速>5%为绿色，否则为蓝色
            return params.value > 5 ? '#67c23a' : '#409eff'
          }
        },
        emphasis: {
          itemStyle: { color: '#2f89cf' }
        }
      }
    ]
  }
  growthBarChart.setOption(growthBarOption)

  // 点击事件：选中省份
  growthBarChart.on('click', params => {
    const province = gdpData.find(item => item.name === params.name)
    selectedProvince.value = province
  })
}

// 渲染增速趋势折线图
const renderTrendLineChart = () => {
  if (trendLineChart) trendLineChart.dispose()
  trendLineChart = echarts.init(trendLineRef.value)

  const trendLineOption = {
    tooltip: {
      trigger: 'axis',
      formatter: params => {
        let res = params[0].axisValue
        params.forEach(item => {
          res += `<br/>${item.seriesName}：${item.value}%`
        })
        return res
      },
      textStyle: { fontSize: 11 }
    },
    legend: {
      top: '0%',
      left: 'center',
      textStyle: { fontSize: 11, color: '#666' }
    },
    grid: {
      left: '5%',
      right: '5%',
      top: '15%',
      bottom: '5%',
      containLabel: true
    },
    xAxis: {
      type: 'category',
      data: ['2019', '2020', '2021', '2022', '2023'],
      axisLabel: {
        fontSize: 11,
        color: '#666'
      },
      axisLine: { lineStyle: { color: '#e0e0e0' } }
    },
    yAxis: {
      type: 'value',
      name: '增速（%）',
      nameTextStyle: { color: '#666', fontSize: 11 },
      axisLabel: {
        fontSize: 10,
        color: '#666'
      },
      axisLine: { lineStyle: { color: '#e0e0e0' } },
      splitLine: { lineStyle: { color: '#f0f0f0' } }
    },
    series: trendData.value,
    color: ['#409eff', '#67c23a', '#e6a23c', '#f56c6c', '#909399']
  }
  trendLineChart.setOption(trendLineOption)
}

// ===================== 交互函数 =====================
// 切换视图（总量/人均）
const switchView = (view) => {
  currentView.value = view
  filterRegion.value = 'all'
  selectedProvince.value = null
  initCharts()
}

// 排序TOP10
const sortTop10 = (type) => {
  sortType.value = type
  renderBarChart()
}

// ===================== 生命周期 =====================
onMounted(() => {
  setTimeout(() => {
    initCharts()
  }, 100)
})

onUnmounted(() => {
  if (mapChart) mapChart.dispose()
  if (barChart) barChart.dispose()
  if (pieChart) pieChart.dispose()
  if (growthBarChart) growthBarChart.dispose()
  if (trendLineChart) trendLineChart.dispose()

  window.removeEventListener('resize', () => {
    mapChart.resize()
    barChart.resize()
    pieChart.resize()
    growthBarChart.resize()
    trendLineChart.resize()
  })
})

// 监听视图切换/筛选条件变化，重新渲染
watch([currentView, filterRegion, sortType], () => {
  initCharts()
})
</script>

<style scoped>
/* 全局容器样式 */
.dashboard-container {
  width: 100%;
  min-height: 100vh;
  padding: 20px;
  box-sizing: border-box;
  background-color: #f8f9fa;
  font-family: "Microsoft YaHei", Arial, sans-serif;
}

/* 页面标题 */
.page-header {
  text-align: center;
  margin-bottom: 20px;
}

.page-header h1 {
  font-size: 28px;
  color: #333;
  margin: 0 0 8px 0;
  font-weight: 600;
}

.page-header .subtitle {
  font-size: 14px;
  color: #666;
  margin: 0 0 10px 0;
}

/* 全局数据备注 */
.data-note {
  font-size: 12px;
  color: #999;
  margin-top: 8px;
  padding: 8px 15px;
  background-color: #f0f8fb;
  border-radius: 6px;
  display: inline-block;
}

.icon-note {
  margin-right: 5px;
}

/* 视图筛选控件 */
.view-filter {
  margin-top: 15px;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
}

.filter-label {
  font-size: 13px;
  color: #666;
}

.filter-btn {
  padding: 6px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: #fff;
  color: #666;
  cursor: pointer;
  font-size: 12px;
  transition: all 0.2s;
}

.filter-btn.active {
  background: #409eff;
  color: #fff;
  border-color: #409eff;
}

.filter-btn:hover {
  border-color: #409eff;
  color: #409eff;
}

/* 主图表卡片 */
.main-chart-card {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  padding: 20px;
  margin-bottom: 20px;
  height: 600px;
  position: relative;
}

.chart-title {
  font-size: 16px;
  color: #333;
  font-weight: 500;
  margin-bottom: 8px;
  padding-left: 5px;
  border-left: 4px solid #409eff;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* 图表交互按钮 */
.chart-action-btn {
  padding: 4px 8px;
  border: 1px solid #eee;
  border-radius: 3px;
  background: #f8f9fa;
  color: #666;
  cursor: pointer;
  font-size: 11px;
  margin-left: 5px;
}

.chart-action-btn:hover {
  background: #e8f4f8;
}

/* 图表解读说明 */
.chart-desc {
  font-size: 12px;
  color: #888;
  margin-bottom: 15px;
  line-height: 1.5;
}

.interactive-tip {
  color: #409eff;
  font-weight: 500;
}

/* 区域标签样式 */
.region-tag {
  display: inline-block;
  padding: 2px 6px;
  margin: 0 2px;
  border-radius: 4px;
  font-size: 11px;
  color: #fff;
}
.region-tag:nth-child(2) { background-color: #409eff; } /* 华东 */
.region-tag:nth-child(4) { background-color: #67c23a; } /* 华南 */
.region-tag:nth-child(6) { background-color: #e6a23c; } /* 华北 */
.region-tag:nth-child(8) { background-color: #f56c6c; } /* 华中 */
.region-tag:nth-child(10) { background-color: #909399; } /* 西南 */
.region-tag:nth-child(12) { background-color: #722ed1; } /* 西北 */
.region-tag:nth-child(14) { background-color: #13c2c2; } /* 东北 */

.map-chart {
  width: 100%;
  height: calc(100% - 60px);
  border-radius: 8px;
}

/* 选中省份详情卡片 */
.province-detail-card {
  position: absolute;
  top: 20px;
  right: 20px;
  width: 300px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  padding: 15px;
  z-index: 10;
  border: 1px solid #e8f4f8;
}

.detail-title {
  font-size: 14px;
  color: #333;
  font-weight: 500;
  margin-bottom: 10px;
  padding-bottom: 8px;
  border-bottom: 1px solid #eee;
}

.detail-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 15px;
}

.detail-item {
  display: flex;
  flex-direction: column;
}

.detail-label {
  font-size: 11px;
  color: #999;
  margin-bottom: 3px;
}

.detail-value {
  font-size: 13px;
  color: #333;
  font-weight: 500;
}

.close-detail-btn {
  width: 100%;
  padding: 6px 0;
  border: 1px solid #eee;
  border-radius: 4px;
  background: #f8f9fa;
  color: #666;
  cursor: pointer;
  font-size: 12px;
}

.close-detail-btn:hover {
  background: #e8f4f8;
  color: #409eff;
}

/* 辅助图表容器 - 第一行 */
.sub-charts-container.row-1 {
  display: grid;
  grid-template-columns: 1fr 2fr 2fr;
  gap: 20px;
  margin-bottom: 20px;
}

/* 辅助图表容器 - 第二行 */
.sub-charts-container.row-2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.full-width {
  grid-column: span 2;
}

/* 统计卡片 */
.stat-card {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  padding: 25px 20px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  background: linear-gradient(135deg, #e8f4f8 0%, #f0f8fb 100%);
}

.stat-title {
  font-size: 16px;
  color: #666;
  margin-bottom: 10px;
  font-weight: 500;
}

.stat-value {
  font-size: 32px;
  color: #409eff;
  font-weight: 700;
  margin-bottom: 8px;
  letter-spacing: 1px;
}

.stat-desc {
  font-size: 12px;
  color: #999;
  margin-bottom: 5px;
}

/* 统计卡片备注 */
.stat-note {
  font-size: 11px;
  color: #aaa;
  margin-top: 5px;
}

/* 辅助图表卡片 */
.sub-chart-card {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  padding: 20px;
  height: 300px;
}

.bar-chart, .pie-chart, .growth-bar-chart, .trend-line-chart {
  width: 100%;
  height: calc(100% - 60px);
  border-radius: 8px;
}

/* 响应式适配 */
@media (max-width: 1600px) {
  .sub-charts-container.row-1 {
    grid-template-columns: 1fr 1fr 1fr;
  }
  .sub-charts-container.row-2 {
    grid-template-columns: 1fr;
  }
  .full-width {
    grid-column: span 1;
  }
}

@media (max-width: 1200px) {
  .sub-charts-container.row-1 {
    grid-template-columns: 1fr;
  }
  .main-chart-card {
    height: 500px;
  }
  .sub-chart-card {
    height: 280px;
  }
  .chart-desc {
    font-size: 11px;
  }
  .province-detail-card {
    width: 250px;
    top: auto;
    bottom: 20px;
  }
}

@media (max-width: 768px) {
  .page-header h1 {
    font-size: 22px;
  }
  .main-chart-card {
    height: 400px;
    padding: 15px;
  }
  .stat-value {
    font-size: 24px;
  }
  .region-tag {
    display: block;
    margin: 3px 0;
    width: fit-content;
  }
  .view-filter {
    flex-wrap: wrap;
  }
}
</style>