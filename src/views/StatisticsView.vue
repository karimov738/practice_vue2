<script>
import StatisticsComponent from '@/components/StatisticsComponent.vue';
import HeaderActionsComponent from '@/components/HeaderActionsComponent.vue';
import MainHeaderComponent from '@/components/MainHeaderComponent.vue';
import PersonCardComponent from '@/components/PersonCardComponent.vue';
import NextMatchComponent from '@/components/NextMatchComponent.vue';
import LatestScoreComponent from '@/components/LatestScoreComponent.vue';
import RankingsComponent from '@/components/RankingsComponent.vue';


export default {
    name: 'StatisticsView',
    components: {
        StatisticsComponent,
        HeaderActionsComponent,
        MainHeaderComponent,
        PersonCardComponent,
        NextMatchComponent,
        LatestScoreComponent,
        RankingsComponent
    }
}
</script>

<template>
    <!-- ========================= STATISTICS VIEW ========================= -->
    <div class="flex flex-col jusstify-between max-w-[1400px] max-2xl:max-w-[1138px] mx-auto pl-7 pr-10 pt-12 h-full">
        <!-- TOP -->
        <div class="flex justify-between">
            <MainHeaderComponent>
                <span>Statistics</span>
            </MainHeaderComponent>
            <HeaderActionsComponent>
                <form class="relative flex items-center bg-white w-65 h-[30px] rounded-[10px]">
                    <input class="absolute w-full h-full text-[#BACCFD] text-[15px] px-4 rounded-[10px]" type="text"
                        placeholder="Search here ...">
                    <!-- search -->
                    <img class="absolute right-4" src="@/image_and_icons/icons/Search.png" alt="">
                </form>
                <!-- settings -->
                <div class=""><img src="@/image_and_icons/icons/Settings.png" alt=""></div>
                <!-- notifications -->
                <div class=""><img src="@/image_and_icons/icons/Notification.png" alt=""></div>
                <!-- profile -->
                <div class=""><img src="@/image_and_icons/images/profile_photo.png" alt=""></div>
            </HeaderActionsComponent>
        </div>
        <!-- LOW SECTION -->
        <div class="flex gap-5 justify-between mt-6 h-full">
            <!-- LEFT CONTENT -->
            <div class="flex flex-col gap-10 w-[90%]">
                <StatisticsComponent>
                    <template v-slot:diagram>
                        <div class="flex gap-6 justify-center items-center">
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
                            <div class="flex flex-col justify-between h-[60%]">
                                <div class="bg-[linear-gradient(130deg,_#CE9FFC,_#7367F0)] w-[10px] h-[10px]"></div>
                                <div class="bg-[linear-gradient(130deg,_#FFF6B7,_#F6416C)] w-[10px] h-[10px]"></div>
                                <div class="bg-[linear-gradient(130deg,_#FFE985,_#FA742B)] w-[10px] h-[10px]"></div>
                            </div>
                        </div>
                    </template>
                </StatisticsComponent>
                <header class="flex justify-between">
                    <div class="text-[25px] text-[#353E6C] font-bold">
                        <span>Latest Scores</span>
                    </div>
                </header>
                <LatestScoreComponent></LatestScoreComponent>
                <RankingsComponent />
            </div>
            <!-- RIGHT CONTENT -->
            <div class="flex flex-col w-1/2">
                <PersonCardComponent cardClass="rounded-b-[0px]">

                </PersonCardComponent>
                <NextMatchComponent nameClass="text-[10px] text-[#121212] font-bold"
                    cardContentClass="h-full rounded-t-[0px] justify-center border-t border-solid border-[#DEDEDE]"
                    person1Class="flex-col-reverse !gap-1"
                    person2Class="flex-col !gap-1">
                    <template v-slot:header>
                        <span class="text-[25px]">Next Match</span>
                    </template>
                </NextMatchComponent>
            </div>
        </div>
    </div>
</template>