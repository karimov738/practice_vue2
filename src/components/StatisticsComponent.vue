<script>

</script>

<template>
    <!-- ========================= STATISTICS COMPONENT ========================= -->
    <div class="flex flex-col gap-6">
        <!-- Header -->
        <div class="text-xl text-[#353E6C] font-bold ">
            <span>Statistic</span>
        </div>
        <!-- STATISTIC CARDS -->
        <div class="flex gap-5">
            <!-- Statistics card -->
            <div class="flex flex-col justify-between bg-white px-8 py-11 rounded-[30px] h-80">
                <!-- card top -->
                <div class="flex justify-between">
                    <!-- left button -->
                    <img src="@/image_and_icons/icons/arrow_left_mini.svg" alt="">
                    <!-- year -->
                    <span class="text-xl text-[#121212] font-medium">2019</span>
                    <!-- right button -->
                    <img src="@/image_and_icons/icons/arrow_right_mini.svg" alt="">
                </div>
                <!-- statistic scales -->
                <div class="flex gap-2">
                    <div class="flex flex-col items-center gap-[10px] text-[10px] text-[#BACCFD]"><img
                            src="@/image_and_icons/icons/scale_1.png" alt="">01</div>
                    <div class="flex flex-col items-center gap-[10px] text-[10px] text-[#BACCFD]"><img
                            src="@/image_and_icons/icons/scale_2.png" alt="">02</div>
                    <div class="flex flex-col items-center gap-[10px] text-[10px] text-[#BACCFD]"><img
                            src="@/image_and_icons/icons/scale_3.png" alt="">03</div>
                    <div class="flex flex-col items-center gap-[10px] text-[10px] text-[#BACCFD]"><img
                            src="@/image_and_icons/icons/scale_4.png" alt="">04</div>
                    <div class="flex flex-col items-center gap-[10px] text-[10px] text-[#BACCFD]"><img
                            src="@/image_and_icons/icons/scale_5.png" alt="">05</div>
                    <div class="flex flex-col items-center gap-[10px] text-[10px] text-[#BACCFD]"><img
                            src="@/image_and_icons/icons/scale_6.png" alt="">06</div>
                    <div class="flex flex-col items-center gap-[10px] text-[10px] text-[#BACCFD]"><img
                            src="@/image_and_icons/icons/scale_7.png" alt="">07</div>
                    <div class="flex flex-col items-center gap-[10px] text-[10px] text-[#BACCFD]"><img
                            src="@/image_and_icons/icons/scale_8.png" alt="">08</div>
                    <div class="flex flex-col items-center gap-[10px] text-[10px] text-[#BACCFD]"><img
                            src="@/image_and_icons/icons/scale_9.png" alt="">09</div>
                    <div class="flex flex-col items-center gap-[10px] text-[10px] text-[#BACCFD]"><img
                            src="@/image_and_icons/icons/scale_10.png" alt="">10</div>
                    <div class="flex flex-col items-center gap-[10px] text-[10px] text-[#BACCFD]"><img
                            src="@/image_and_icons/icons/scale_11.png" alt="">11</div>
                    <div class="flex flex-col items-center gap-[10px] text-[10px] text-[#BACCFD]"><img
                            src="@/image_and_icons/icons/scale_12.png" alt="">12</div>
                </div>
            </div>

            <!-- Global Statistics card -->
            <div class="flex flex-col items-center gap-4 h-80 bg-white pt-6 pb-3 w-full rounded-[30px] text-center">
                <!-- header -->
                <div class="text-xl text-[#121212] font-medium">
                    <span>Global Statistic</span>
                </div>
                <!-- diagram -->
                <div>
                    <img src="@/image_and_icons/images/circle_diagram.png" alt="">
                </div>
                <!-- colors -->
                <div class="flex justify-between w-[40%]">
                    <div class="bg-[linear-gradient(130deg,_#CE9FFC,_#7367F0)] w-[10px] h-[10px]"></div>
                    <div class="bg-[linear-gradient(130deg,_#FFF6B7,_#F6416C)] w-[10px] h-[10px]"></div>
                    <div class="bg-[linear-gradient(130deg,_#FFE985,_#FA742B)] w-[10px] h-[10px]"></div>
                </div>
            </div>
        </div>
    </div>
</template>