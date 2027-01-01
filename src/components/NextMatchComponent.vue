<script>
export default {
    props: {
        nameClass: {
            type: String,
            default: 'text-[25px] text-[#121212] font-bold'
        },
        cardContentClass: {
            type: String,
            default: ''
        },
        person1Class: {
            type: String,
            default: ''
        },
        person2Class: {
            type: String,
            default: ''
        }
    }
}
</script>

<template>
    <!-- ========================= NEXT MATCH COMPONENT ========================= -->
    <div class="h-full">
        <div :class="[
            'flex flex-col gap-5 w-full bg-white pt-5 pb-8 px-6 rounded-[30px]',cardContentClass]">
            <!-- header and date -->
            <div class="flex justify-between items-center">
                <!-- header -->
                <div class="text-xl text-[#353E6C] font-bold">
                    <slot name="header"></slot>
                </div>
                <!-- data -->
                <div class="flex gap-3 text-xs text-[#BACCFD]">
                    <span>18 January 2020</span>
                    <img src="@/image_and_icons/icons/calendar.svg" alt="">
                </div>
            </div>
            <!-- rivals -->
            <div class="flex items-center justify-center gap-7">
                <!-- person 1 -->
                <div :class="['flex gap-10 items-center justify-between', person1Class]">
                    <!-- left text -->
                    <div>
                        <div :class="nameClass">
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
                <div :class="['flex gap-10 items-center justify-between', person2Class]">
                    <!-- image -->
                    <div>
                        <img src="@/image_and_icons/images/Avatar_2.png" alt="">
                    </div>
                    <!-- left text -->
                    <div>
                        <div :class="nameClass">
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
    </div>

</template>