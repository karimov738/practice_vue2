<script>
import StatisticsComponent from '@/components/StatisticsComponent.vue';
import PersonCardComponent from '@/components/PersonCardComponent.vue';
import ScoresMiniComponent from '@/components/ScoresMiniComponent.vue';
import HeaderActionsComponent from '@/components/HeaderActionsComponent.vue';
import RankingsComponent from '@/components/RankingsComponent.vue';
import MainHeaderComponent from '@/components/MainHeaderComponent.vue';
import NextMatchComponent from '@/components/NextMatchComponent.vue';

export default {
    name: 'ShowcaseView',
    components: {
        StatisticsComponent,
        PersonCardComponent,
        ScoresMiniComponent,
        HeaderActionsComponent,
        RankingsComponent,
        MainHeaderComponent,
        NextMatchComponent
    }
}
</script>

<template class="maxh[920px]">
    <!-- ========================= SHOWCASE VIEW ========================= -->
    <div class="flex flex-col justify-between max-w-[1400px] max-2xl:max-w-[1138px] mx-auto pl-7 pr-10 pt-12 h-full">
        <!-- TOP -->
        <div class="flex items-center justify-between">
            <!-- Live Scores Button -->
            <MainHeaderComponent>
                <button><img src="@/image_and_icons/icons/arrow_left.svg" alt=""></button>
                <span>Live Scores</span>
            </MainHeaderComponent>
            <!-- profile settings and other shit -->
            <HeaderActionsComponent>
                <!-- search -->
                <div class=""><img src="@/image_and_icons/icons/Search.png" alt=""></div>
                <!-- settings -->
                <div class=""><img src="@/image_and_icons/icons/Settings.png" alt=""></div>
                <!-- notifications -->
                <div class=""><img src="@/image_and_icons/icons/Notification.png" alt=""></div>
                <!-- profile -->
                <div class=""><img src="@/image_and_icons/images/profile_photo.png" alt=""></div>
            </HeaderActionsComponent>
        </div>
        <div class="flex justify-between gap-5 mt-6 h-full">
            <!-- LEFT CONTENT -->
            <div class="flex flex-col gap-10 w-full">
                <NextMatchComponent>
                    <template v-slot:header>
                        Your Next Match
                    </template>
                </NextMatchComponent>

                <StatisticsComponent>
                    <template v-slot:header>
                        <span>Statistics</span>
                    </template>
                    <template v-slot:diagram>
                        <div class="flex flex-col gap-4 items-center">
                            <!-- diagram -->
                            <div class="relative">
                                <img src="@/image_and_icons/images/circle_diagram.png" alt="">
                                <!-- text -->
                                <div class="absolute top-[38%] left-[31%]">
                                    <h1 class="text-xl text-[#121212] font-bold">23 Wins</h1>
                                    <h1 class="text-[15px] text-[#BACCFD]">(75%)</h1>
                                </div>
                            </div>
                            <!-- colors -->
                            <div class="flex justify-between w-[30%]">
                                <div class="bg-[linear-gradient(130deg,_#CE9FFC,_#7367F0)] w-[10px] h-[10px]"></div>
                                <div class="bg-[linear-gradient(130deg,_#FFF6B7,_#F6416C)] w-[10px] h-[10px]"></div>
                                <div class="bg-[linear-gradient(130deg,_#FFE985,_#FA742B)] w-[10px] h-[10px]"></div>
                            </div>
                        </div>
                    </template>
                </StatisticsComponent>
                
                <RankingsComponent />
            </div>

            <!-- RIGHT CONTENT -->
            <div class="flex flex-col justify-between gap-5 w-[55%]">
                <PersonCardComponent />
                <ScoresMiniComponent />
            </div>
        </div>
    </div>

</template>