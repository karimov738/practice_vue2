<script>



</script>

<template>
    <!-- ========================= NEXT MATCH COMPONENT ========================= -->
    <div class="flex flex-col gap-6 p-5 bg-white rounded-[30px]">
        <div class="flex flex-col gap-4">
            <slot></slot>
            <!-- Top -->
            <!-- <header class="flex justify-between">
                <div class="text-xl text-[#121212] font-medium">
                    <span>Latest Scores</span>
                </div>
            </header> -->
            <!-- tenis type -->
            <div class="flex justify-between gap-4 text-[#BACCFD]">
                <div>
                    <a class="text-[#16DBCC] bg-[#DCFAF8] px-[6px] py-1 rounded-[5px]" href="#">Singles</a>
                    <a class="px-[6px] py-1 rounded-[5px]" href="#">Doubles</a>
                    <a class="px-[6px] py-1 rounded-[5px]" href="#">Mixed Doubles</a>
                </div>

                <!-- button -->
                <div>
                    <a class="text-[15px] text-[#276BF0] font-semibold" href="#">View All</a>
                </div>
            </div>
            <!-- tournament -->
            <div class="flex gap-3">
                <img src="@/image_and_icons/icons/user.svg" alt="">
                <span>WTA - SINGLES: Australia Open, hard</span>
                <img src="@/image_and_icons/icons/star.svg" alt="">
            </div>
        </div>

        <!-- players stats -->
        <div class="flex justify-between text-[#353E6C] text-[15px]">
            <!-- players -->
            <div class="flex flex-col justify-center gap-2 border-r border-solid border-[#DEDEDE] pr-6">
                <div><span class="font-semibold">Anindita Rahmawati (IDN)</span></div>
                <div><span>Naomi Osaka (JPN)</span></div>
            </div>
            <!-- stats -->
            <div class="flex justify-between font-semibold w-1/2">
                <!-- stat 1 -->
                <div class="flex flex-col gap-2 justify-around py-3 text-center bg-[#BACCFD] rounded-[15px] w-11 ">
                    <span class="block">30</span>
                    <span class="block">15</span>
                </div>
                <!-- stat 2 -->
                <div class="flex flex-col gap-2 justify-around py-3 text-center bg-[#BACCFD] rounded-[15px] w-11 ">
                    <span class="block">2</span>
                    <span class="block">0</span>
                </div>
                <!-- stat 3 -->
                <div class="flex flex-col gap-2 justify-around py-3 text-center bg-[#BACCFD] rounded-[15px] w-11 ">
                    <span class="block">6</span>
                    <span class="block">3</span>
                </div>
                <!-- stat 4 -->
                <div class="flex flex-col gap-2 justify-around py-3 text-center bg-[#BACCFD] rounded-[15px] w-11">
                    <span class="block">6</span>
                    <span class="block">6</span>
                </div>
                <!-- status -->
                <div class="bg-[#FFF5D9] h-[40%] mt-2 text-[15px] text-[#FFBB38] rounded-[5px] py-1 px-2">
                    <span>WIN</span>
                </div>
            </div>
        </div>
    </div>
</template>