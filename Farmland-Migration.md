Important method from Cauldron to account for moisture from biome as well as rain.
` public void updateTick(World p_149674_1_, int p_149674_2_, int p_149674_3_, int p_149674_4_, Random p_149674_5_)
    {
        //Almura Start - Add humidity check on the biome
        //System.out.println("Farmland: " + p_149674_2_+ " / " + p_149674_3_+ " / " + p_149674_4_ + " Rain: " + p_149674_1_.getBiomeGenForCoords(p_149674_2_, p_149674_4_).rainfall + " Raining: " + p_149674_1_.isRaining());
        //if (!this.func_149821_m(p_149674_1_, p_149674_2_, p_149674_3_, p_149674_4_) && !p_149674_1_.canLightningStrikeAt(p_149674_2_, p_149674_3_ + 1, p_149674_4_) && !(p_149674_1_.getBiomeGenForCoords(p_149674_2_, p_149674_4_).rainfall > 0.4))
        if (!this.func_149821_m(p_149674_1_, p_149674_2_, p_149674_3_, p_149674_4_) && !p_149674_1_.canLightningStrikeAt(p_149674_2_, p_149674_3_ + 1, p_149674_4_) && !p_149674_1_.isRaining() && !(p_149674_1_.getBiomeGenForCoords(p_149674_2_, p_149674_4_).rainfall > 0.5))
        // Almura End
        {
            int l = p_149674_1_.getBlockMetadata(p_149674_2_, p_149674_3_, p_149674_4_);

            if (l > 0)
            {
             // Almura start - Prevent Rain Fade
                org.bukkit.block.Block block = p_149674_1_.getWorld().getBlockAt(p_149674_2_, p_149674_3_, p_149674_4_);

                if (CraftEventFactory.callBlockFadeEvent(block, Blocks.dirt).isCancelled())
                {
                    //System.out.println("FarmLand event cancelled");
                    return;
                }

                // Almura end
                //System.out.println("BlockFarmLand meta reduced by 1");
                p_149674_1_.setBlockMetadataWithNotify(p_149674_2_, p_149674_3_, p_149674_4_, l - 1, 2);
            }
            else if (!this.func_149822_e(p_149674_1_, p_149674_2_, p_149674_3_, p_149674_4_) && !(p_149674_1_.getBiomeGenForCoords(p_149674_2_, p_149674_4_).rainfall > 0.4))
            {
                // CraftBukkit start
                org.bukkit.block.Block block = p_149674_1_.getWorld().getBlockAt(p_149674_2_, p_149674_3_, p_149674_4_);

                if (CraftEventFactory.callBlockFadeEvent(block, Blocks.dirt).isCancelled())
                {
                    return;
                }

                // CraftBukkit end
                p_149674_1_.setBlock(p_149674_2_, p_149674_3_, p_149674_4_, Blocks.dirt);
            }
        }
        else
        {
            //System.out.println("Set Max Moisture on Farmland Block");
            p_149674_1_.setBlockMetadataWithNotify(p_149674_2_, p_149674_3_, p_149674_4_, 7, 2);
        }
    }`