<script>
import StatisticsComponent from '@/components/StatisticsComponent.vue';
import PersonCardComponent from '@/components/PersonCardComponent.vue';
import ScoresMiniComponent from '@/components/ScoresMiniComponent.vue';
import HeaderActionsComponent from '@/components/HeaderActionsComponent.vue';
import RankingsComponent from '@/components/RankingsComponent.vue';

export default {
    name: 'ShowcaseView',
    components: {
        StatisticsComponent,
        PersonCardComponent,
        ScoresMiniComponent,
        HeaderActionsComponent,
        RankingsComponent
    }
}
</script>

<template class="max-h-[920px]">
    <!-- ========================= SHOWCASE VIEW ========================= -->
    <div class="flex flex-col justify-between max-w-[1138px] mx-auto pl-7 pr-10 pt-12 h-full">
        <!-- TOP -->
        <div class="flex items-center justify-between">
            <!-- Live Scores Button -->
            <div class="flex items-center gap-5 text-[30px] font-semibold text-[#3C3F88]">
                <button><img src="@/image_and_icons/icons/arrow_left.svg" alt=""></button>
                <span>Live Scores</span>
            </div>
            <HeaderActionsComponent/>
        </div>
        <div class="flex gap-5 mt-6 h-full">
            <!-- LEFT CONTENT -->
            <div class="flex flex-col gap-6 ">
                <!-- Next Match Card -->
                <div class="w-163 bg-white p-5 rounded-[30px] mt-5">
                    <!-- header and date -->
                    <div class="flex justify-between items-center">
                        <!-- header -->
                        <div class="text-xl text-[#353E6C] font-bold">
                            <span>Your Next Match</span>
                        </div>
                        <!-- data -->
                        <div class="text-xs text-[#BACCFD]">
                            <span>18 January 2020</span>
                        </div>
                    </div>
                    <!-- rivals -->
                    <div class="flex items-center justify-center gap-8">
                        <!-- person 1 -->
                        <div class="flex gap-10 items-center justify-between">
                            <!-- left text -->
                            <div>
                                <div class="text-[25px] text-[#121212] font-bold">
                                    <span>Naomi O.</span>
                                </div>
                                <!-- location -->
                                <div class="text-[10px] text-[#BACCFD] font-light">
                                    <span>Japan</span>
                                </div>
                            </div>
                            <!-- image -->
                            <div>
                                <img src="@/image_and_icons/images/Avatar.png" alt="">
                            </div>
                        </div>

                        <div class="flex flex-col gap-2">
                            <div class="w-[6px] h-[6px] bg-[#1657FF] rounded-[50%]"></div>
                            <div class="w-[6px] h-[6px] bg-[#1657FF] rounded-[50%]"></div>
                        </div>

                        <!-- person 2 -->
                        <div class="flex gap-11 items-center justify-between">
                            <!-- image -->
                            <div>
                                <img src="@/image_and_icons/images/Avatar_2.png" alt="">
                            </div>
                            <!-- left text -->
                            <div>
                                <div class="text-[25px] text-[#121212] font-bold">
                                    <span>Anindita R.</span>
                                </div>
                                <!-- location -->
                                <div class="text-[10px] text-[#BACCFD] font-light">
                                    <span>Indonesia</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <StatisticsComponent />
                <RankingsComponent />
            </div>

            <!-- RIGHT CONTENT -->
            <div class="flex flex-col justify-between">
                <PersonCardComponent />
                <ScoresMiniComponent />
            </div>
        </div>
    </div>

</template>