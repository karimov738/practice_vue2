<script>

</script>

<template>
    <!-- ========================= SCORES MINI COMPONENT ========================= -->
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
            <div class="flex justify-between">
                <img src="@/image_and_icons/icons/user.svg" alt="">
                <span>WTA - SINGLES: Australia Open, hard</span>
                <img src="@/image_and_icons/icons/star.svg" alt="">
            </div>
        </div>
        <!-- player-stats -->
        <div class="flex flex-col gap-4">
            <!-- Player 1 -->
            <div class="flex justify-between items-center">
                <!-- player name -->
                <span class="text-[15px] font-semibold tracking-[0.5px]">Anindita R. (IDN)</span>
                <!-- points -->
                <div class="flex items-center gap-[22px]">
                    <!-- points -->
                    <ul class="flex gap-10 text-[15px] font-semibold tracking-[0.5px]">
                        <li>2</li>
                        <li>6</li>
                        <li>6</li>
                    </ul>
                    <!-- status -->
                    <div class="bg-[#FFF5D9] text-[15px] text-[#FFBB38] rounded-[5px] py-1 px-2">
                        <span>WIN</span>
                    </div>
                </div>
            </div>

            <!-- Player 2 -->
            <div class="flex justify-between items-center">
                <!-- player name -->
                <span class="text-[15px] tracking-[0.5px]">Naomi O. (JPN)</span>
                <div class="flex items-center gap-[22px]">
                    <!-- points -->
                    <ul class="flex gap-10 text-[15px] font-semibold tracking-[0.5px]">
                        <li>0</li>
                        <li>3</li>
                        <li>1</li>
                    </ul>
                    <!-- status -->
                    <div class="bg-white text-white bg-[#FFF5D9] text-[15px] text-[#FFBB38] rounded-[5px] py-1 px-2">
                        <span>WIN</span>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>