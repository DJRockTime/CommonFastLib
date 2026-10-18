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
                        <div
                            ref="pieChartRef"
                            class="chart-canvas pie-canvas"
                        ></div>
                    </div>
                </section>

                <section class="chart-panel bar-panel">
                    <header class="panel-header">
                        <h2 class="panel-title">EDM异常码统计</h2>
                        <p class="panel-unit">单位:个</p>
                    </header>

                    <div class="chart-viewport">
                        <div
                            ref="barChartRef"
                            class="chart-canvas bar-canvas"
                        ></div>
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

const pieChartRef = ref<HTMLDivElement | null>(null);
const barChartRef = ref<HTMLDivElement | null>(null);

let pieChart: ECharts | null = null;
let barChart: ECharts | null = null;
let resizeObserver: ResizeObserver | null = null;

const colors = {
    blue: "#087cf5",
    cyan: "#45d9df",
    purple: "#4b3fd1",
    text: "#202c40",
    muted: "#8b98ad",
    grid: "#edf0f4",
};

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
        extraCssText:
            "box-shadow: 0 3px 12px rgba(25, 35, 55, 0.12); border-radius: 4px;",
        textStyle: { color: "#30394a", fontSize: 13 },
        formatter: (params: unknown) => {
            const item = params as {
                name?: string;
                value?: number;
                percent?: number;
            };
            return `${item.name ?? ""}<br/>数量：${Number(item.value ?? 0).toLocaleString()}`;
        },
    },
    legend: {
        bottom: 4,
        left: "center",
        itemWidth: 14,
        itemHeight: 14,
        itemGap: 28,
        icon: "circle",
        textStyle: {
            color: "#44516a",
            fontSize: 14,
        },
    },
    series: [
        {
            name: "异常文档数量",
            type: "pie",
            radius: ["0%", "65%"],
            center: ["50%", "48%"],
            minAngle: 2,
            avoidLabelOverlap: true,
            itemStyle: {
                borderColor: "#fff",
                borderWidth: 2,
            },
            label: {
                show: true,
                position: "outside",
                color: "#30394a",
                fontSize: 14,
                formatter: (params) =>
                    Number(params.value ?? 0).toLocaleString(),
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
                itemStyle: {
                    shadowBlur: 12,
                    shadowColor: "rgba(30, 60, 100, 0.16)",
                },
            },
            data: [
                { value: 43734, name: "E00003" },
                { value: 19998, name: "E00005" },
                { value: 19994, name: "E00007" },
            ],
        },
    ],
};

const barOption: EChartsOption = {
    animation: true,
    animationDuration: 500,
    color: [colors.blue, colors.cyan],
    grid: {
        top: 36,
        left: 70,
        right: 24,
        bottom: 116,
        containLabel: false,
    },
    tooltip: {
        trigger: "axis",
        axisPointer: { type: "shadow" },
        backgroundColor: "#ffffff",
        borderColor: "#eef0f3",
        borderWidth: 1,
        padding: [8, 10],
        extraCssText:
            "box-shadow: 0 3px 12px rgba(25, 35, 55, 0.12); border-radius: 4px;",
        textStyle: { color: "#30394a", fontSize: 13 },
        valueFormatter: (value) => Number(value).toLocaleString(),
    },
    legend: {
        bottom: 4,
        left: "center",
        itemWidth: 14,
        itemHeight: 14,
        itemGap: 24,
        icon: "circle",
        textStyle: {
            color: "#44516a",
            fontSize: 14,
        },
        data: ["异常文档编码数", "异常文档数量"],
    },
    xAxis: {
        type: "category",
        data: ["70020", "70032", "70003"],
        axisTick: { show: false },
        axisLine: { lineStyle: { color: "#d5d9e0" } },
        axisLabel: {
            color: "#58657a",
            fontSize: 14,
            margin: 16,
        },
    },
    yAxis: {
        type: "value",
        min: 0,
        max: 50000,
        interval: 10000,
        axisTick: { show: false },
        axisLine: { show: false },
        axisLabel: {
            color: "#68758a",
            fontSize: 12,
            margin: 14,
            formatter: (value: number) => Number(value).toLocaleString(),
        },
        splitLine: {
            show: true,
            lineStyle: { color: colors.grid, width: 1 },
        },
    },
    dataZoom: [
        {
            type: "slider",
            xAxisIndex: 0,
            bottom: 56,
            height: 24,
            start: 0,
            end: 100,
            showDetail: false,
            brushSelect: false,
            borderColor: "#d5d9e0",
            backgroundColor: "#e9ebef",
            fillerColor: "rgba(70, 190, 230, 0.22)",
            handleStyle: {
                color: "#0784e8",
                borderColor: "#0784e8",
            },
            moveHandleSize: 7,
            dataBackground: {
                lineStyle: { color: "#b9c4d2" },
                areaStyle: { color: "#e0e5ec" },
            },
            selectedDataBackground: {
                lineStyle: { color: "#42c9e5" },
                areaStyle: { color: "#b9e8f4" },
            },
        },
    ],
    series: [
        {
            name: "异常文档编码数",
            type: "bar",
            barWidth: 16,
            barGap: "200%",
            data: [10000, 1, 4],
            label: {
                show: true,
                position: "top",
                distance: 5,
                color: "#30394a",
                fontSize: 13,
                formatter: (params) =>
                    Number(params.value ?? 0).toLocaleString(),
            },
            itemStyle: {
                borderRadius: [7, 7, 0, 0],
            },
        },
        {
            name: "异常文档数量",
            type: "bar",
            barWidth: 16,
            data: [43734, 5, 19998],
            label: {
                show: true,
                position: "top",
                distance: 5,
                color: "#30394a",
                fontSize: 13,
                formatter: (params) =>
                    Number(params.value ?? 0).toLocaleString(),
            },
            itemStyle: {
                borderRadius: [7, 7, 0, 0],
            },
        },
    ],
};

function initCharts() {
    if (pieChartRef.value && !pieChart) {
        pieChart = echarts.init(pieChartRef.value);
        pieChart.setOption(pieOption);
    }

    if (barChartRef.value && !barChart) {
        barChart = echarts.init(barChartRef.value);
        barChart.setOption(barOption);
    }
}

function resizeCharts() {
    pieChart?.resize();
    barChart?.resize();
}

onMounted(async () => {
    await nextTick();
    initCharts();

    if (typeof ResizeObserver !== "undefined") {
        resizeObserver = new ResizeObserver(() => {
            resizeCharts();
        });

        if (pieChartRef.value?.parentElement) {
            resizeObserver.observe(pieChartRef.value.parentElement);
        }
        if (barChartRef.value?.parentElement) {
            resizeObserver.observe(barChartRef.value.parentElement);
        }
    }

    window.addEventListener("resize", resizeCharts);
});

onBeforeUnmount(() => {
    resizeObserver?.disconnect();
    resizeObserver = null;
    window.removeEventListener("resize", resizeCharts);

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
    min-height: 480px;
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
    min-height: 480px;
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
    grid-template-columns: minmax(600px, 1fr) minmax(600px, 1fr);
    width: 100%;
    min-width: 1200px;
    height: calc(100% - 8px);
    min-height: 400px;
}

.chart-panel {
    box-sizing: border-box;
    display: flex;
    min-width: 600px;
    min-height: 0;
    flex-direction: column;
    padding: 14px 24px 0;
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
    min-height: 340px;
    width: 100%;
}

.chart-canvas {
    display: block;
    flex: 0 0 auto;
    min-height: 340px;
    height: 100%;
}

.pie-canvas {
    width: 100%;
    min-width: 540px;
}

.bar-canvas {
    width: 100%;
    min-width: 540px;
}

@media (max-width: 1280px) {
    .chart-panel {
        padding-right: 18px;
        padding-left: 18px;
    }

    .panel-title {
        font-size: 21px;
    }
}
</style>
