<template>
    <div class="exception-code-page">
        <fieldset class="chart-fieldset">
            <legend class="fieldset-legend">异常码分布</legend>

            <div class="chart-layout">
                <section class="chart-panel pie-panel">
                    <header class="panel-header">
                        <h2 class="panel-title">Dright异常文档数量</h2>
                        <p class="panel-unit">单位:个</p>
                    </header>

                    <div class="chart-viewport">
                        <div ref="pieChartRef" class="chart-canvas pie-canvas"></div>
                    </div>
                </section>

                <section class="chart-panel bar-panel">
                    <header class="panel-header">
                        <h2 class="panel-title">EDM异常码统计</h2>
                        <p class="panel-unit">上下独立刻度 · 中心为 0 · 自动固定间距 80px 视图</p>
                    </header>

                    <div class="chart-viewport bar-viewport">
                        <div ref="barChartRef" class="chart-canvas bar-canvas"></div>
                    </div>
                </section>
            </div>
        </fieldset>
    </div>
</template>

<script setup lang="ts">
import { nextTick, onBeforeUnmount, onMounted, ref } from "vue";
import * as echarts from "echarts";
import type { ECharts, EChartsOption } from "echarts";

interface ExceptionRecord {
    code: string;
    documentCount: number;
    encodingCount: number;
}

const pieChartRef = ref<HTMLDivElement | null>(null);
const barChartRef = ref<HTMLDivElement | null>(null);

let pieChart: ECharts | null = null;
let barChart: ECharts | null = null;
let resizeObserver: ResizeObserver | null = null;
let barResizeTimer: number | undefined;

const colors = {
    blue: "#087cf5",
    cyan: "#45d9df",
    purple: "#4b3fd1",
    text: "#202c40",
    muted: "#8b98ad",
    grid: "#edf0f4",
};

// 1. 自动生成100条演示数据（E70001 - E70100），并加入突发大数（百万、千万、亿级），用于验证大数排版
const generateMockData = (): ExceptionRecord[] => {
    const data: ExceptionRecord[] = [];
    const baseCodes = ["70020", "70032", "70003", "70008", "70011", "70015", "70018", "70021", "70025", "70029", "70035"];
    
    // 先塞入原始前3组及部分原有数据
    baseCodes.forEach((code, index) => {
        let doc = 5;
        let enc = 1;
        if (code === "70020") { doc = 43734; enc = 10000; }
        if (code === "70003") { doc = 19998; enc = 4; }
        if (code === "70008") { doc = 1; enc = 150000; }
        if (code === "70015") { doc = 2; enc = 120000; }
        if (code === "70025") { doc = 6; enc = 140000; }
        
        data.push({
            code: `E${code}`,
            documentCount: doc,
            encodingCount: enc
        });
    });

    // 补齐到100条数据，并随机生成一些普通数据或大数
    for (let i = 1; i <= 100; i++) {
        const paddedNum = String(i).padStart(5, '0');
        const codeStr = `E${paddedNum}`;
        
        // 避免重复已有编码
        if (data.some(d => d.code === codeStr)) continue;

        let documentCount = Math.floor(Math.random() * 200) + 1;
        let encodingCount = Math.floor(Math.random() * 500) + 1;

        // 埋入大数测试空间能力
        if (i === 12) {
            documentCount = 12500000; // 千万级
            encodingCount = 850000;
        } else if (i === 45) {
            documentCount = 50000;
            encodingCount = 120000000; // 亿级
        } else if (i === 78) {
            documentCount = 4500000; // 百万级
            encodingCount = 65000000;
        }

        data.push({
            code: codeStr,
            documentCount,
            encodingCount,
        });
    }

    // 2. 按异常码 E70001, E70002 ... 进行升序排序
    data.sort((a, b) => a.code.localeCompare(b.code, undefined, { numeric: true, sensitivity: 'base' }));
    
    return data.slice(0, 100); // 严格确保100条
};

const records: ExceptionRecord[] = generateMockData();

/**
 * 计算四等分刻度弹性算法
 */
function getFourPartScale(values: number[]) {
    const maxValue = Math.max(0, ...values.map((value) => Number(value) || 0));

    if (maxValue === 0) {
        return { max: 4, interval: 1 };
    }

    const rawStep = maxValue / 4;
    const magnitude = Math.pow(10, Math.floor(Math.log10(rawStep)));
    const normalized = rawStep / magnitude;

    const niceFactors = [1, 2, 4, 8, 10];
    const factor = niceFactors.find((item) => item >= normalized) ?? 10;
    const interval = factor * magnitude;

    return {
        max: interval * 4,
        interval,
    };
}

function formatNumber(value: number) {
    return Number(value ?? 0).toLocaleString("en-US");
}

const pieOption: EChartsOption = {
    animation: true,
    animationDuration: 500,
    color: [colors.blue, colors.cyan, colors.purple],
    tooltip: {
        trigger: "item",
        backgroundColor: "#ffffff",
        borderColor: "#eef0f3",
        borderWidth: 1,
        padding: [8, 10],
        extraCssText: "box-shadow: 0 3px 12px rgba(25, 35, 55, 0.12); border-radius: 4px;",
        textStyle: { color: "#30394a", fontSize: 13 },
        formatter: (params: unknown) => {
            const item = params as { name?: string; value?: number; };
            return `${item.name ?? ""}<br/>数量：${formatNumber(Number(item.value ?? 0))}`;
        },
    },
    legend: {
        bottom: 4,
        left: "center",
        itemWidth: 14,
        itemHeight: 14,
        itemGap: 28,
        icon: "circle",
        textStyle: { color: "#44516a", fontSize: 14 },
    },
    series: [
        {
            name: "异常文档数量",
            type: "pie",
            radius: ["0%", "65%"],
            center: ["50%", "48%"],
            minAngle: 2,
            avoidLabelOverlap: true,
            itemStyle: { borderColor: "#fff", borderWidth: 2 },
            label: {
                show: true,
                position: "outside",
                color: "#30394a",
                fontSize: 14,
                formatter: (params) => formatNumber(Number(params.value ?? 0)),
            },
            labelLine: {
                show: true,
                length: 18,
                length2: 14,
                lineStyle: { color: "#c6cbd3", width: 1.2 },
            },
            emphasis: {
                scale: true,
                scaleSize: 5,
                itemStyle: { shadowBlur: 12, shadowColor: "rgba(30, 60, 100, 0.16)" },
            },
            data: [
                { value: 43734, name: "E00003" },
                { value: 19998, name: "E00005" },
                { value: 19994, name: "E00007" },
            ],
        },
    ],
};

function createBarOption(): EChartsOption {
    const categories = records.map((item) => item.code);
    const documentValues = records.map((item) => item.documentCount);
    const encodingValues = records.map((item) => item.encodingCount);

    const upperScale = getFourPartScale(documentValues);
    const lowerScale = getFourPartScale(encodingValues);

    // 核心瑕疵修复设计：根据单柱 80px 动态算窗口百分比或数据视窗区间（完美兼顾大数空隙）
    // 假设初始容器实际宽度能支撑大概 6~7 根柱子（最舒适视觉，防止100个拉满挤成一条线）
    const totalCount = categories.length;
    const defaultVisibleCount = 7; 
    
    // 通过 startValue 和 endValue 限定绝对柱数窗口，无论多大基数，开局绝不拥挤！
    const zoomStartValue = 0;
    const zoomEndValue = Math.min(defaultVisibleCount - 1, totalCount - 1);

    return {
        animation: true,
        animationDuration: 400,
        color: [colors.blue, colors.cyan],
        tooltip: {
            trigger: "axis",
            axisPointer: { type: "line", lineStyle: { color: "#aab5c4", type: "dashed" } },
            backgroundColor: "#ffffff",
            borderColor: "#eef0f3",
            borderWidth: 1,
            padding: [8, 10],
            extraCssText: "box-shadow: 0 3px 12px rgba(25, 35, 55, 0.12); border-radius: 4px;",
            textStyle: { color: "#30394a", fontSize: 13 },
            formatter: (params: unknown) => {
                const items = Array.isArray(params) ? params : [params];
                const first = items[0] as { axisValue?: string };
                const lines = items.map((raw) => {
                    const item = raw as { marker?: string; seriesName?: string; value?: number; };
                    return `${item.marker ?? ""}${item.seriesName ?? ""}：${formatNumber(Number(item.value ?? 0))}`;
                });
                return [
                    `<div style="font-weight:600;margin-bottom:6px;">${first?.axisValue ?? ""}</div>`,
                    ...lines,
                ].join("<br/>");
            },
        },
        legend: {
            top: 4,
            left: "center",
            itemWidth: 14,
            itemHeight: 14,
            itemGap: 24,
            icon: "circle",
            textStyle: { color: "#44516a", fontSize: 13 },
            data: ["异常文档数量", "异常文档编码数"],
        },
        // 两个grid紧密拼接：上方占 14%~48%，下方占 48%~82%，中间无缝垂直连接共用中线0
        grid: [
            { top: "14%", left: 95, right: 35, height: "34%", containLabel: false },
            { top: "48%", left: 95, right: 35, height: "34%", containLabel: false },
        ],
        xAxis: [
            {
                type: "category",
                gridIndex: 0,
                data: categories,
                boundaryGap: true,
                axisLine: { show: true, onZero: false, lineStyle: { color: "#aeb8c6", width: 1.2 } },
                axisTick: { show: false },
                axisLabel: { show: false },
            },
            {
                type: "category",
                gridIndex: 1,
                data: categories,
                boundaryGap: true,
                position: "top",
                axisLine: { show: false },
                axisTick: { show: false },
                axisLabel: { show: false },
            },
            {
                type: "category",
                gridIndex: 1,
                position: "bottom",
                data: categories,
                boundaryGap: true,
                axisLine: { show: false },
                axisTick: { show: false },
                axisLabel: {
                    show: true,
                    color: "#58657a",
                    fontSize: 12,
                    margin: 12,
                    interval: 0,
                    hideOverlap: true,
                },
            },
        ],
        yAxis: [
            {
                type: "value",
                gridIndex: 0,
                min: 0,
                max: upperScale.max,
                interval: upperScale.interval,
                axisTick: { show: false },
                axisLine: { show: false },
                axisLabel: {
                    color: "#68758a",
                    fontSize: 11,
                    margin: 12,
                    formatter: (value: number) => formatNumber(value),
                },
                splitNumber: 4,
                splitLine: { show: true, lineStyle: { color: colors.grid, width: 1 } },
            },
            {
                type: "value",
                gridIndex: 1,
                min: 0,
                max: lowerScale.max,
                interval: lowerScale.interval,
                inverse: true, // 核心：反转 Y 轴，实现向下生长
                axisTick: { show: false },
                axisLine: { show: false },
                axisLabel: {
                    color: "#68758a",
                    fontSize: 11,
                    margin: 12,
                    formatter: (value: number) => formatNumber(value),
                },
                splitNumber: 4,
                splitLine: { show: true, lineStyle: { color: colors.grid, width: 1 } },
            },
        ],
        dataZoom: [
            {
                type: "slider",
                xAxisIndex: [0, 1, 2],
                filterMode: "filter",
                show: true,
                bottom: 8,
                height: 24,
                startValue: zoomStartValue,
                endValue: zoomEndValue,
                // 用户建设性意见：限定最高与最低缩放跨度，防止 100~1000 条拉满时挤成死线
                minValueSpan: 4, 
                maxValueSpan: 12, // 配合 80px 左右的间距，完美承载亿级大数的左右留白空间
                showDetail: false,
                brushSelect: false,
                zoomLock: false,
                borderColor: "#d5d9e0",
                backgroundColor: "#e9ebef",
                fillerColor: "rgba(8, 124, 245, 0.16)",
                handleSize: 16,
                handleStyle: { color: "#0784e8", borderColor: "#0784e8" },
                moveHandleSize: 8,
                dataBackground: {
                    lineStyle: { color: "#b9c4d2" },
                    areaStyle: { color: "#e0e5ec" },
                },
                selectedDataBackground: {
                    lineStyle: { color: "#42c9e5" },
                    areaStyle: { color: "#b9e8f4" },
                },
            },
            {
                type: "inside",
                xAxisIndex: [0, 1, 2],
                filterMode: "filter",
                startValue: zoomStartValue,
                endValue: zoomEndValue,
                minValueSpan: 4,
                maxValueSpan: 12,
                zoomOnMouseWheel: true,
                moveOnMouseMove: true,
                moveOnMouseWheel: true,
            },
        ],
        series: [
            {
                name: "异常文档数量",
                type: "bar",
                xAxisIndex: 0,
                yAxisIndex: 0,
                barWidth: 26, // 调宽单柱体，让大数显示更和谐
                barMinHeight: 2,
                data: documentValues,
                label: {
                    show: true,
                    position: "top",
                    distance: 5,
                    color: "#30394a",
                    fontSize: 11,
                    fontWeight: "bold",
                    formatter: (params) => formatNumber(Number(params.value ?? 0)),
                },
                itemStyle: { color: colors.blue, borderRadius: [4, 4, 0, 0] },
                emphasis: { itemStyle: { shadowBlur: 8, shadowColor: "rgba(8, 124, 245, 0.3)" } },
            },
            {
                name: "异常文档编码数",
                type: "bar",
                xAxisIndex: 1,
                yAxisIndex: 1,
                barWidth: 26,
                barMinHeight: 2,
                data: encodingValues,
                label: {
                    show: true,
                    position: "bottom",
                    distance: 5,
                    color: "#30394a",
                    fontSize: 11,
                    fontWeight: "bold",
                    formatter: (params) => formatNumber(Number(params.value ?? 0)),
                },
                itemStyle: { color: colors.cyan, borderRadius: [0, 0, 4, 4] },
                emphasis: { itemStyle: { shadowBlur: 8, shadowColor: "rgba(69, 217, 223, 0.35)" } },
            },
        ],
    };
}

function initCharts() {
    if (pieChartRef.value && !pieChart) {
        pieChart = echarts.init(pieChartRef.value);
        pieChart.setOption(pieOption);
    }

    if (barChartRef.value && !barChart) {
        barChart = echarts.init(barChartRef.value);
        barChart.setOption(createBarOption());
    }
}

function resizeCharts() {
    pieChart?.resize();
    barChart?.resize();
}

function handleResize() {
    window.clearTimeout(barResizeTimer);
    barResizeTimer = window.setTimeout(() => { resizeCharts(); }, 80);
}

onMounted(async () => {
    await nextTick();
    initCharts();

    if (typeof ResizeObserver !== "undefined") {
        resizeObserver = new ResizeObserver(handleResize);
        if (pieChartRef.value?.parentElement) resizeObserver.observe(pieChartRef.value.parentElement);
        if (barChartRef.value?.parentElement) resizeObserver.observe(barChartRef.value.parentElement);
    }

    window.addEventListener("resize", handleResize);
});

onBeforeUnmount(() => {
    resizeObserver?.disconnect();
    resizeObserver = null;
    window.clearTimeout(barResizeTimer);
    window.removeEventListener("resize", handleResize);

    pieChart?.dispose();
    barChart?.dispose();
    pieChart = null;
    barChart = null;
});
</script>

<style scoped>
.exception-code-page {
    box-sizing: border-box;
    width: 100%;
    min-width: 0;
    height: 100%;
    min-height: 520px;
    overflow: auto;
    background: #fff;
    color: #202c40;
    font-family: "Microsoft YaHei", "PingFang SC", Arial, sans-serif;
}

.chart-fieldset {
    box-sizing: border-box;
    position: relative;
    width: 100%;
    min-width: 0;
    min-height: 520px;
    height: 100%;
    margin: 0;
    padding: 18px 12px 12px;
    border: 1px solid #f0f2f5;
    background: #fff;
}

.fieldset-legend {
    box-sizing: border-box;
    margin-left: 0;
    padding: 7px 24px 8px;
    border: 1px solid #b9d9ff;
    background: #fff;
    box-shadow: 0 0 10px rgba(0, 115, 255, 0.28);
    color: #111;
    font-size: 25px;
    font-weight: 700;
    letter-spacing: 2px;
    line-height: 1.35;
}

.chart-layout {
    box-sizing: border-box;
    display: grid;
    grid-template-columns: minmax(500px, 1fr) minmax(700px, 1.3fr);
    width: 100%;
    min-width: 1200px;
    height: calc(100% - 8px);
    min-height: 440px;
}

.chart-panel {
    box-sizing: border-box;
    display: flex;
    min-width: 500px;
    min-height: 0;
    flex-direction: column;
    padding: 14px 24px 0;
}

.bar-panel {
    min-width: 700px;
}

.chart-panel + .chart-panel {
    border-left: 1px solid #f0f2f5;
}

.panel-header {
    flex: 0 0 auto;
    padding: 0 0 4px;
}

.panel-title {
    margin: 0;
    color: #17243a;
    font-size: 23px;
    font-weight: 600;
    line-height: 1.5;
}

.panel-unit {
    margin: 7px 0 0;
    color: #8b98ad;
    font-size: 14px;
    line-height: 1.5;
}

.chart-viewport {
    position: relative;
    display: flex;
    flex: 1 1 auto;
    align-items: center;
    justify-content: center;
    min-width: 0;
    min-height: 360px;
    width: 100%;
}

.chart-canvas {
    display: block;
    flex: 0 0 auto;
    min-height: 360px;
    height: 100%;
}

.pie-canvas {
    width: 100%;
    min-width: 460px;
}

.bar-canvas {
    width: 100%;
    min-width: 660px;
}

@media (max-width: 1280px) {
    .chart-panel {
        padding-right: 18px;
        padding-left: 18px;
    }
    .panel-title { font-size: 21px; }
}
</style>