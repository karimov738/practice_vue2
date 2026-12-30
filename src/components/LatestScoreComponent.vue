<script>

</script>

<template>
    <!-- ========================= NEXT MATCH COMPONENT ========================= -->
    <div class="flex flex-col gap-6 p-5 bg-white rounded-[30px]">
        <div class="flex flex-col gap-4">
            <!-- Top -->
            <header class="flex justify-between">
                <div class="text-xl text-[#121212] font-medium">
                    <span>Latest Scores</span>
                </div>
                <!-- button -->
                <a class="text-[15px] text-[#276BF0] font-semibold" href="#">View All</a>
            </header>
            <!-- tenis type -->
            <div class="flex gap-4 text-[#BACCFD]">
                <a class="text-[#16DBCC] bg-[#DCFAF8] px-[6px] py-1 rounded-[5px]" href="#">Singles</a>
                <a class="px-[6px] py-1 rounded-[5px]" href="#">Doubles</a>
                <a class="px-[6px] py-1 rounded-[5px]" href="#">Mixed Doubles</a>
            </div>
            <!-- tournament -->
            <div class="flex gap-3">
                <img src="@/image_and_icons/icons/user.svg" alt="">
                <span>WTA - SINGLES: Australia Open, hard</span>
                <img src="@/image_and_icons/icons/star.svg" alt="">
            </div>
        </div>

        <!-- players stats -->
        <div class="flex justify-between text-[#353E6C] text-[15px] pr-6">
            <!-- players border-r-1 border-[#DEDEDE] -->
            <div class="">
                <div><span class="font-semibold">Anindita Rahmawati (IDN)</span></div>
                <div><span>Naomi Osaka (JPN)</span></div>
            </div>
            <!-- stats -->
            <div class="flex justify-between">
                <!-- stat 1 -->
                <div>
                    <span class="block">30</span>
                    <span class="block">15</span>
                </div>
                <!-- stat 2 -->
                <div>
                    <span class="block">2</span>
                    <span class="block">0</span>
                </div>
                <!-- stat 3 -->
                <div>
                    <span class="block">6</span>
                    <span class="block">3</span>
                </div>
                <!-- stat 4 -->
                <div>
                    <span class="block">6</span>
                    <span class="block">6</span>
                </div>
            </div>
        </div>
    </div>
</template>